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

/// online-first ; réseau/5xx → cache local, ou l'échec s'il n'y en a pas ;
/// 4xx → Left(Failure).
Future<Either<Failure, T>> readOnlineFirst<T>({
  required ConnectivityService connectivity,
  required FutureOr<T?> Function() readLocal,  // null = jamais lu ; ex. local.getAll()
  required Future<T> Function() fetchRemote,    // ex. remote.getAll()
  Future<void> Function(T remote)? cache,       // ex. local.save(data) ; cf. 06 §6.4
  T Function(T value)? postProcess,             // ex. tri, appliqué local ET distant
}) async {
  T finalize(T v) => postProcess != null ? postProcess(v) : v;

  Future<Either<Failure, T>> fallback(Failure cause) async {
    final local = await readLocal();
    return local == null ? Left(cause) : Right(finalize(local));
  }

  try {
    if (await connectivity.checkConnection()) {
      try {
        final remote = await fetchRemote();
        if (cache != null) await cacheQuietly(() => cache(remote));
        return Right(finalize(remote));
      } catch (e, st) {
        if (_serveLocalOnFailure(e)) return fallback(toFailure(e, st));
        return Left(toFailure(e, st)); // 4xx -> Failure typé (cf. 02)
      }
    }
    return fallback(const NetworkFailure());
  } catch (e, st) {
    return Left(toFailure(e, st));
  }
}
```

**L'écriture du cache a son propre `try`.** Dans le même `try` que l'appel, un
échec de Hive tomberait dans le `catch`, ne serait pas une erreur réseau, et une
lecture **réussie** deviendrait un `Left`. L'écran afficherait une erreur alors que
le serveur a répondu.

## 3.3 Usage dans un Repository (remote + local)

```dart
class AlimentRepository {
  final AlimentApiProvider remote;
  final AlimentLocalProvider local;
  final ConnectivityService connectivity;
  AlimentRepository(this.remote, this.local, this.connectivity);

  Future<Either<Failure, List<Aliment>>> getAliments() {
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
test('online + erreur réseau → cache local', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => [9, 9],
    fetchRemote: () async => throw Exception('TimeoutException'),
  );
  expect(r.getOrElse(() => []), [9, 9]);
});

test('online + 5xx → cache local', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => [5],
    fetchRemote: () async => throw ApiHttpException(statusCode: 503, message: 'down'),
  );
  expect(r.getOrElse(() => []), [5]);
});

test('online + 401 → Left(AuthFailure)', () async {
  final r = await readOnlineFirst<List<int>>(
    connectivity: _FakeConnectivity(true),
    readLocal: () => [9],
    fetchRemote: () async =>
        throw ApiHttpException(statusCode: 401, message: 'x', withCurrentToken: true),
  );
  expect(r.isLeft(), isTrue);
  r.fold((f) => expect(f, isA<AuthFailure>()), (_) {});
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
    readLocal: () => <int>[],
    fetchRemote: () async => [1],
  );
  expect(r.getOrElse(() => [-1]), isEmpty);
});
```

> Comparer le **contenu** (`getOrElse`) et non l'objet `Right` (égalité de listes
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
    return Left(toFailure(e, st));
  }
}
```

Vécu (AYIFA) : servir un verdict en cache aurait affiché « certificat authentique »
pour un titre révoqué depuis, précisément le cas que la révocation doit couvrir.
L'écran dit qu'il ne peut pas vérifier hors ligne.
