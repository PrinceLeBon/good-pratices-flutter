# 6. File de synchronisation (replay & réconciliation)

Quand une écriture se fait hors ligne (ou sur erreur réseau), on applique
l'effet **localement** et on enfile une **opération de sync** qui sera **rejouée**
à la reconnexion. C'est ce qui rend l'app utilisable sans réseau, sans perte.

## 6.1 Modèles d'opération — `SyncXxx`

Une op de sync décrit **quoi rejouer**. Un modèle par entité, persisté (Hive).

```dart
class SyncAliment {
  final String id;          // id de l'op (uuid)
  final String type;        // 'create' | 'update' | 'delete'
  final Aliment aliment;    // payload complet à rejouer
  final DateTime timestamp; // ordre de rejeu (FIFO)
  bool synced;              // déjà rejoué ?
  bool failed;              // refusée ou en erreur : gardée et visible (§6.3)
}
```

Toutes les ops vivent dans **une box `sync_queue`** (ordre FIFO par timestamp).

## 6.2 Enfiler (côté Repository, branche offline)

```dart
final op = SyncAliment(
  id: const Uuid().v8(),
  type: 'create',
  aliment: newAliment,       // le modèle avec son id LOCAL
  timestamp: DateTime.now(),
  synced: false,
);
await storeLock.run(() async {
  await syncService.addToSyncQueue(type: 'create', syncOperation: op); // d'abord
  await local.save(newAliment);                                        // ensuite
});
```

**Mise en file et écriture locale forment une seule opération.** Sinon une relecture
qui se glisse entre les deux voit une ligne modifiée sans écriture en attente, et
l'écrase (§6.4.1). Hive n'a pas de transaction : on partage un **verrou unique**
entre cette écriture et la relecture du miroir.

```dart
class StoreLock {
  Future<void> _tail = Future.value();

  Future<T> run<T>(Future<T> Function() body) {
    final result = _tail.then((_) => body());
    _tail = result.then((_) {}, onError: (_) {}); // un échec ne bloque pas la suite
    return result;
  }
}
```

**La file d'abord.** Le verrou ne protège pas d'un arrêt de l'app entre les deux.
Dans cet ordre, il reste une opération à rejouer qui ne se voit pas encore à
l'écran (l'hydratation la rattrape, §6.5) ; dans l'ordre inverse, la saisie ne
partirait jamais.

## 6.3 Rejeu — `SyncService.performSync()`

À la reconnexion, on rejoue la file **dans l'ordre** :

```
pour chaque op non synchronisée et non refusée (FIFO) :
   rejouer via le Repository, mais SANS ré-appliquer l'effet local
   (applyLocalEffects: false) — l'effet a déjà été appliqué offline.
   une exception s'échappe : la signaler avec sa pile, marquer l'op, continuer
   si succès réseau : marquer synced = true, réconcilier les ids
   sinon, selon outcomeOf(failure) :
      stop    : arrêter la passe sans rien marquer, on réessaiera
      refused : marquer l'op en échec, continuer avec la suivante
```

Seul un **vrai refus** abandonne une opération :

```dart
enum ReplayOutcome { stop, refused }

ReplayOutcome outcomeOf(Failure f) => switch (f) {
  NetworkFailure() || ServerFailure() || AuthFailure() => ReplayOutcome.stop,
  // Jeton périmé, délai dépassé, trop de requêtes : rien n'est refusé.
  ClientFailure(statusCode: 401 || 408 || 429) => ReplayOutcome.stop,
  ClientFailure() || ForbiddenFailure() || CacheFailure() || UnknownFailure() =>
    ReplayOutcome.refused,
};
```

Une opération en échec reste **visible et protégée** (§6.4.1) ; « Réessayer » repart
de la ligne locale. Une opération qui reçoit toujours une erreur serveur bloque la
file : le rapport d'erreur doit le faire voir.

Points cruciaux :

- **`applyLocalEffects: false` au rejeu** : sinon l'effet est appliqué **deux
  fois** (une fois offline, une fois au replay). Le repo doit accepter un flag
  `isReplay`/`applyLocalEffects` pour sauter l'effet local pendant la sync.
- **`isReplay: true`** : ne pas ré-enfiler l'op (elle est déjà dans la file) et
  ne pas recréer offline si toujours hors ligne → renvoyer `Left` « pending ».
- **Ordre FIFO** : les ops dépendantes (créer un lot puis une vente sur ce lot)
  doivent se rejouer dans l'ordre de création.

**La passe ne s'arrête jamais sur une exception.**

1. La passe appelle le Repository dans une fonction qui **ne lève jamais** : une
   exception imprévue arrêterait la file pour de bon.
2. Une file chaînée par `previous.then(...)` a toujours un `onError`.
3. Le rejeu **ne lit pas l'état « hors ligne »** : il tente l'appel, et un
   `NetworkFailure` reporte l'opération (horloge injectée).
4. Une libération de lignes venue de l'extérieur **attend la passe en vol**, sinon
   la garde contre les boucles voit une boucle qui n'existe pas.

La règle 1 est la seule exception à « une `Error` est relancée »
([02](02-reseau-et-erreurs.md) §2.4) : ici elle est rattrapée, **envoyée au rapport
d'erreur avec sa pile**, et l'opération est marquée en échec.

## 6.4 Réconciliation des ids local ↔ serveur

Offline, on a généré un **id local (uuid)**. Au replay, le serveur renvoie son
**id définitif**. Deux stratégies :

1. **Mapping d'ids** (`IdMappingService`, box `id_mappings`) : on stocke
   `idLocal → idServeur` et on remplace les références. Nécessaire quand d'autres
   entités référencent cet id.
2. **Miroir complet** : pour les familles « id généré serveur sans référence
   externe » (ex. réajustements), on **remplace la liste locale** par la liste
   serveur au refresh, sans besoin de mapping. Deux garde-fous s'imposent
   (§6.4.1 et §6.4.2).

Astuce **forward de l'id local** : si le backend accepte de créer avec l'id
fourni, envoyer l'id local → `idLocal == idServeur`, plus de réconciliation à
faire (utilisé pour les référentiels comme les catégories).

**Ce que le serveur ne rend qu'une fois est un paramètre obligatoire.** L'id
serveur ou un doublon détecté ne sont portés que par la réponse à l'envoi. La méthode
qui les écrit les demande **sans valeur par défaut**, pour qu'aucun appelant ne les
oublie :

```dart
Future<void> markSynced(SyncAliment op,
    {required String serverId, required bool duplicate});
```

### 6.4.1 La relecture n'écrase jamais ce qui attend dans la file

Remplacer la liste locale par la liste serveur efface une retouche faite hors
ligne et pas encore envoyée. Juste avant d'écrire le miroir, le Repository lit les
identifiants qui ont une **écriture en attente** dans la file, **échecs compris** :

- ces lignes ne sont **ni effacées ni réécrites** dans leur saisie ;
- elles reçoivent seulement les champs que le **serveur possède** (statut,
  horodatages, id définitif).

```dart
Future<void> mirror(List<Bien> fromServer) => storeLock.run(() async {
  final pending = await sync.unsyncedClientIds(); // échecs compris
  final current = {for (final b in local.getAll()?.value ?? <Bien>[]) b.clientId: b};
  final next = <Bien>[
    for (final s in fromServer)
      pending.contains(s.clientId) && current[s.clientId] != null
          ? current[s.clientId]!.withServerFields(s) // garde la saisie locale
          : s,
    // Créées hors ligne, encore inconnues du serveur : on les garde.
    ...current.values.where((b) =>
        pending.contains(b.clientId) &&
        !fromServer.any((s) => s.clientId == b.clientId)),
  ];
  await local.replaceAll(next);
});
```

La frontière entre champs serveur et champs de saisie (`withServerFields`) se
**teste champ par champ** : un champ oublié d'un côté est soit une saisie perdue,
soit un statut serveur jamais reçu.

### 6.4.2 Seule une lecture complète remplace la copie

Une lecture **incomplète** n'efface rien : pagination arrêtée en route (borne
atteinte, page en échec), réponse tronquée. Dans ce cas, on met à jour les lignes
lues (`putAll`) sans supprimer celles qui n'ont pas été relues. Le remplacement
complet (`replaceAll`) n'a lieu qu'après la **dernière page** lue avec succès.

Une réponse **vide mais complète** est valide : le serveur fait autorité, et
l'utilisateur a pu tout supprimer. Elle remplace la copie (sous réserve du §6.4.1).

## 6.5 Hydratation à la reconnexion / au login

Après un `performSync()` réussi, **réconcilier l'état** en re-tirant les données
serveur (les lectures passent par [`readOnlineFirst`](03-lecture-offline-first.md)).
Ce re-tirage respecte les deux garde-fous du §6.4 : une op restée en échec garde
sa ligne locale intacte.
Un `HydrationService` orchestre le pull de tous les référentiels au login /
retour réseau.

## 6.6 Idempotence (indispensable)

Le rejeu peut arriver **plusieurs fois** (crash, double reconnexion). Donc :

- Effets en **valeur absolue** quand possible (`stock = X` plutôt que `+= n`).
- Le backend doit tolérer un rejeu (id fourni → upsert, ou détection de doublon).
  S'il ne le tolère pas, l'écriture ne va **pas** dans la file (§6.6.1).
- Une op déjà `synced` n'est jamais rejouée.

### 6.6.1 Une écriture a trois issues : réussie, échouée, incertaine

Quand la requête est partie (ou que rien ne prouve le contraire : délai dépassé,
coupure après envoi) et que la réponse manque, l'issue est **incertaine** : le
serveur a peut-être fait l'écriture. Pour une écriture qu'il ne sait pas
dédoublonner :

- **ne jamais la renvoyer automatiquement** ;
- **relire l'état serveur** avant de conclure ; une relecture qui montre l'effet
  attendu vaut succès ;
- **garder le brouillon** tant que l'issue n'est pas connue ;
- **le dire** à l'écran (« vérification en cours »).

Relire aussi l'état **juste avant** une écriture que le serveur ne contrôle pas.

## 6.7 Pièges connus

- **Double effet** : oublier `applyLocalEffects:false` au replay.
- **Doublon** : recréer offline pendant un replay (oublier `isReplay`).
- **Op fantôme** : enfiler une op qui échouera côté serveur (validation offline
  absente) → elle « disparaît » au refresh. Valider offline comme le backend.
- **Relecture qui écrase** : un refresh qui remplace la liste efface une saisie
  encore en file (§6.4.1), ou les lignes des pages non lues (§6.4.2).
- **createdAt à minuit** : un item créé offline avec `createdAt` = minuit passe
  sous les items serveur du même jour dans un tri par `createdAt`. Utiliser un
  timestamp complet en UTC à la création offline.
