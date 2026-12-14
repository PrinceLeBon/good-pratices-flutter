# 3. Lecture offline-first — `readOnlineFirst`

Toute lecture passe par **un seul helper** qui orchestre `remote` + `local`.
Objectif : **une liste ne se vide jamais** à cause d'un timeout.

C'est la politique **par défaut**. Une donnée critique de fraîcheur en est exclue
(§3.5).

## 3.1 Politique (table de décision)

| Situation | Retour |
|---|---|
| En ligne + succès | données **serveur** (+ `local.save`) |
| Réseau KO (timeout/socket) | **cache local** (`Right`) |
| Serveur en panne (5xx) | **cache local** (`Right`) |
| Hors ligne | **cache local** (`Right`) |
| Réseau KO, 5xx ou hors ligne, **sans copie locale** | **`Left`** de l'échec qui a causé le repli (`NetworkFailure`, `ServerFailure`) |
| Erreur client 4xx (ex. 401) | **`Left(Failure)`** |

Pourquoi 5xx → cache mais 4xx → `Failure` : une panne serveur est transitoire ;
une erreur client (401/400) doit remonter pour que l'app réagisse (reconnexion).

**Sans copie locale, le repli rend un échec, pas une liste vide.** « Vous n'avez
rien » et « je ne sais pas » sont deux écrans différents. Un `Right([])` servi à
quelqu'un qui n'a jamais eu de réseau lui affirme qu'il n'a aucune donnée. D'où
la convention de `readLocal` : il rend **`null` quand rien n'a jamais été lu**, et
une liste vide seulement quand le serveur a réellement répondu une liste vide. Le
`LocalProvider` garde donc trace d'une lecture réussie (par exemple une clé
`fetchedAt` dans la box), puisqu'une box vide ne dit pas si elle a déjà été remplie.

**Exception, à déclarer lecture par lecture.** Une lecture **secondaire** (une
recherche, par exemple) peut servir le cache, marqué comme ancien, quand le serveur
la refuse. **Jamais** sur un 401 ni un 403, et jamais pour une lecture critique de
fraîcheur (§3.5). Le Repository dit en commentaire pourquoi.

## 3.2 Le helper

```dart
import 'dart:async';
import 'package:dartz/dartz.dart';

bool _serveLocalOnFailure(Object e) =>
    isNetworkError(e) || (e is ApiHttpException && e.isServerError);

/// Le succès serveur prime : un échec d'écriture du cache est journalisé, pas rendu.
Future<void> cacheQuietly(Future<void> Function() write) async {
  try {
    await write();
  } catch (e, st) {
    reportError(e, st); // rapport d'erreur, sans toucher au résultat
  }
}

/// Ce que rend le cache : la valeur et sa date de réception.
final class Received<T> {
  const Received(this.value, this.receivedAt);
  final T value;
  final DateTime receivedAt;
}

/// Ce que rend une lecture : la valeur, sa date, et pourquoi elle n'est pas fraîche.
final class Load<T> {
  const Load(this.value, {required this.receivedAt, this.staleBecause});
  final T value;
  final DateTime receivedAt;
  final Failure? staleBecause; // null = fraîche ; sinon l'échec qui a causé le repli
  bool get isStale => staleBecause != null;
}

/// online-first ; réseau/5xx → cache local, ou l'échec s'il n'y en a pas ;
/// 4xx → Left(Failure).
Future<Either<Failure, Load<T>>> readOnlineFirst<T>({
  required ConnectivityService connectivity,
  required FutureOr<Received<T>?> Function() readLocal, // null = jamais lu ; ex. local.getAll()
  required Future<T> Function() fetchRemote,    // ex. remote.getAll()
  Future<void> Function(T remote)? cache,       // ex. local.save(data) ; cf. 06 §6.4
  T Function(T value)? postProcess,             // ex. tri, appliqué local ET distant
  bool Function()? stillSameSession,            // §3.6 : faux → ne pas écrire en cache
}) async {
  T finalize(T v) => postProcess != null ? postProcess(v) : v;

  Future<Either<Failure, Load<T>>> fallback(Failure cause) async {
    final local = await readLocal();
    if (local == null) return Left(cause);
    return Right(Load(finalize(local.value),
        receivedAt: local.receivedAt, staleBecause: cause));
  }

  try {
    if (await connectivity.checkConnection()) {
      try {
        final remote = await fetchRemote();
        final receivedAt = DateTime.now().toUtc();
        if (cache != null && (stillSameSession?.call() ?? true)) {
          await cacheQuietly(() => cache(remote));
        }
        return Right(Load(finalize(remote), receivedAt: receivedAt));
      } catch (e, st) {
        if (_serveLocalOnFailure(e)) return fallback(toFailureAndReport(e, st)); // 10 §10.2
        return Left(toFailureAndReport(e, st)); // 4xx -> Failure typé (cf. 02)
      }
    }
    return fallback(const NetworkFailure());
  } catch (e, st) {
    return Left(toFailureAndReport(e, st));
  }
}
```

**L'écriture du cache a son propre `try`.** Dans le même `try` que l'appel, un
échec de Hive tomberait dans le `catch`, ne serait pas une erreur réseau, et une
lecture **réussie** deviendrait un `Left`. L'écran afficherait une erreur alors que
le serveur a répondu.

**Dire d'où vient la donnée.** `Load<T>` porte la date de réception et, en cas de
repli, l'échec qui l'a causé. L'écran peut afficher « hors ligne, données du
3 décembre » au lieu de présenter une copie ancienne comme fraîche, et le suivi
des erreurs peut **compter les replis** sans rien deviner. Le cache garde donc la
date de réception avec la valeur ([09](09-cache-hive.md) §9.2).

## 3.3 Usage dans un Repository (remote + local)

```dart
class AlimentRepository {
  final AlimentApiProvider remote;
  final AlimentLocalProvider local;
  final ConnectivityService connectivity;
  AlimentRepository(this.remote, this.local, this.connectivity);

  Future<Either<Failure, Load<List<Aliment>>>> getAliments() {
    return readOnlineFirst<List<Aliment>>(
      connectivity: connectivity,
      readLocal: () => local.getAll(),
      fetchRemote: () => remote.getAliments(),
      cache: (list) => local.save(list),
    );
  }
}
```

> C'est la version factorisée + affinée du classique `try { api } catch { cache }`.
> Le `try/catch` maison sert le cache **même sur une vraie erreur** (ex. 401) ;
> `readOnlineFirst` distingue réseau/5xx (→ cache) de 4xx (→ `Failure`).

## 3.4 Testabilité (un test pour tous les repos)

Helper **pur** → un seul test couvre la politique de **tous** les repos. Faux
`ConnectivityService` (override `checkConnection`).

```dart
final _t0 = DateTime.utc(2026, 12, 3);
List<int> valueOf(Either<Failure, Load<List<int>>> r) =>
    r.fold((_) => [-1], (l) => l.value);

test('online + erreur réseau → cache local, marqué ancien', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => Received([9, 9], _t0),
    fetchRemote: () async => throw Exception('TimeoutException'),
  );
  expect(valueOf(r), [9, 9]);
  r.fold((_) => fail('Left inattendu'), (l) {
    expect(l.staleBecause, isA<NetworkFailure>());
    expect(l.receivedAt, _t0);
  });
});

test('online + 5xx → cache local', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => Received([5], _t0),
    fetchRemote: () async => throw ApiHttpException(statusCode: 503, message: 'down'),
  );
  expect(valueOf(r), [5]);
});

test('online + succès → valeur fraîche', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => Received([9], _t0),
    fetchRemote: () async => [1],
  );
  r.fold((_) => fail('Left inattendu'), (l) {
    expect(l.value, [1]);
    expect(l.isStale, isFalse);
  });
});

test('online + 401 → Left(AuthFailure)', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => Received([9], _t0),
    fetchRemote: () async =>
        throw ApiHttpException(statusCode: 401, message: 'x', withCurrentToken: true),
  );
  r.fold((f) => expect(f, isA<AuthFailure>()), (_) => fail('Right inattendu'));
});

test('hors ligne + rien en cache → Left(NetworkFailure)', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(false),
    readLocal: () => null,
    fetchRemote: () async => [1],
  );
  r.fold((f) => expect(f, isA<NetworkFailure>()), (_) => fail('Right inattendu'));
});

test('hors ligne + cache vide mais déjà lu → Right([])', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(false),
    readLocal: () => Received(<int>[], _t0),
    fetchRemote: () async => [1],
  );
  expect(valueOf(r), isEmpty);
});
```

> Comparer le **contenu** (`l.value`) et non l'objet `Right` (égalité de listes
> par identité).

## 3.5 Lecture critique de fraîcheur : jamais de cache

Le repli sur cache protège d'un écran vide ; il ne doit pas servir une information
devenue fausse. **Une donnée dont la péremption est le sujet ne se met pas en
cache** : certificat, solde, droit d'accès, statut de validation.

Pour reconnaître le cas : *la donnée peut-elle être révoquée, expirée ou retirée
entre deux consultations, et l'afficher périmée peut-il nuire ?* Si oui :

| Situation | Retour |
|---|---|
| En ligne + succès | données **serveur**, **sans** `local.save` |
| Hors ligne, réseau KO ou 5xx | **`Left(Failure)`**, jamais de cache |

```dart
Future<Either<Failure, Certificate>> verify(String id) async {
  if (!await connectivity.checkConnection()) return const Left(NetworkFailure());
  try {
    return Right(await remote.verify(id));
  } catch (e, st) {
    return Left(toFailureAndReport(e, st));
  }
}
```

Vécu (AYIFA) : servir un verdict en cache aurait affiché « certificat authentique »
pour un titre révoqué depuis, précisément le cas que la révocation doit couvrir.
L'écran dit qu'il ne peut pas vérifier hors ligne.

## 3.6 La session qui a envoyé la requête est celle qui écrit la réponse

Une réponse peut arriver **après** une déconnexion ou un changement de compte. La
purge du cache à la fin de session ([09](09-cache-hive.md) §9.9) ne suffit pas :
la réponse arrivée ensuite le remplirait avec les données de l'ancien compte.

- **Avant l'appel**, le Repository relève la session : adresse du serveur **et**
  jeton. Une déconnexion sur le même serveur ne change que le jeton.
- Si la session a changé **avant** l'appel : ne rien demander.
- Si elle a changé **pendant** : rendre la réponse à l'appelant, mais **ne pas
  l'écrire en cache** (`stillSameSession`).
- Dans une chaîne d'appels, comparer après **chaque** `await`.

```dart
final ticket = session.ticket(); // (adresse, jeton)
return readOnlineFirst(
  // ...
  stillSameSession: () => session.isCurrent(ticket),
);
```

## 3.7 Cache d'abord : afficher la copie, puis rafraîchir

`readOnlineFirst` attend le réseau avant de rendre quoi que ce soit. Pour un écran
qui doit s'ouvrir tout de suite, le Repository expose en plus la copie locale :

```dart
Load<List<Aliment>>? getCachedAliments();                 // immédiat, sans réseau
Future<Either<Failure, Load<List<Aliment>>>> getAliments(); // rafraîchissement
```

L'état affiche la copie (si elle existe), puis rafraîchit sans bruit.

- Un **rafraîchissement raté par une panne** (réseau, serveur) ne remplace jamais un
  écran chargé : il ajoute un bandeau. Une session expirée ou un droit refusé, eux,
  le remplacent.
- Un écran affiché **ne repasse jamais par « chargement »**.
- **Jamais** pour une lecture critique de fraîcheur (§3.5).
- Extraire le motif dans un helper dès le troisième usage.
