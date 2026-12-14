# Standards Offline-First — Flutter/Dart

Bonnes pratiques pour les couches **données** (providers remote/local) et
**Repository** d'une app **offline-first**, indépendantes du state management.
À appliquer sur tous mes projets Flutter.

## Sommaire

1. [Architecture en couches](01-architecture-couches.md)
2. [Réseau, erreurs & `Failure`](02-reseau-et-erreurs.md) : `ApiHttp`, `ApiHttpException`, `isNetworkError`, taxonomie `Failure`
3. [Lecture offline-first](03-lecture-offline-first.md) — `readOnlineFirst`
4. [Écriture offline-first](04-ecriture-offline-first.md) — effet local optimiste
5. [Conventions](05-conventions.md) — `Either`, commentaires, DRY, tests
6. [File de synchronisation](06-file-de-sync.md) — `SyncXxx`, replay, réconciliation
7. [Service de connectivité](07-connectivite.md) — interface vs sonde serveur
8. [État agnostique](08-etat-agnostique.md) — un contrat, N state managers (Cubit/GetX/Riverpod…)
9. [Cache local Hive](09-cache-hive.md) — `LocalProvider`, `Box<X>` typée
10. [Observabilité](10-observabilite.md) : point de remontée unique, filtre du rapport d'erreur
11. [Session et jeton](11-session-et-jeton.md) : renouvellement unique, réponses tardives, fin de session

## Le modèle en une image

```
UI
 │
State (Cubit / GetX / Riverpod / ChangeNotifier)   ← adaptateur mince
 │            consomme  Either<Failure, T>
Repository                                          ← orchestre online/offline
 ├── XxxApiProvider    (remote : HTTP via ApiHttp)
 └── XxxLocalProvider  (local  : Box<X> Hive)
```

## Les invariants non négociables

1. **Tout HTTP via un seul client avec timeout** (`ApiHttp`). Jamais de `http` brut.
2. **Une seule `ApiHttpException` typée** (statusCode, code métier, noms des champs).
   Providers la lèvent sur non-2xx et sur réponse inexploitable (rangée avec les 5xx).
   Jamais le corps de la réponse dedans ([02](02-reseau-et-erreurs.md) §2.2).
3. **Une seule `isNetworkError`**. Jamais de copie ni de `.contains('SocketException')`.
4. **Données = 2 providers** : `ApiProvider` (remote) + `LocalProvider` (local).
   Le Repository orchestre ; il ne touche jamais la box directement.
5. **Lecture = `readOnlineFirst`** : réseau/5xx → cache, ou l'échec s'il n'y a pas de
   copie ; 4xx → `Failure`. Elle rend un `Load<T>` qui dit d'où vient la donnée et de
   quand elle date. Exception : une donnée **critique de fraîcheur** (qui peut
   être révoquée, expirée ou retirée) ne se sert jamais du cache ([03](03-lecture-offline-first.md) §3.5).
6. **Écriture offline-first par défaut** : réseau → effet local + file de sync
   (si le serveur tolère le rejeu, sinon l'issue est incertaine : aucun renvoi
   automatique) ;
   4xx/5xx → `Failure`. Exception : une écriture que le serveur peut annuler ou
   contester, qui engage de l'argent, ou qui dépend d'un état qu'il recalcule, est
   **en ligne seulement** : ni file ni effet optimiste ([04](04-ecriture-offline-first.md) §4.0).
7. **Contrat Repository = `Either<Failure, T>`**, agnostique du state management.
   `Failure` est une `sealed class` : le compilateur vérifie que chaque cas est traité.
   Forme équivalente acceptée : un `Result<T>` scellé (`Ok` / `Err`), voir [05](05-conventions.md).
   `Either<String, T>` est interdit dans le code neuf ; le code existant migre par
   fonctionnalité (§5.4).
8. **`toFailure` est la seule table erreur → `Failure`.** 401 = session expirée
   seulement avec le jeton courant ; 403 = refus de droit, jamais une déconnexion ;
   une `Error` (défaut du code) est relancée avec sa pile, jamais convertie.

## Checklist (nouveau module)

- [ ] `data/models/`, `data/providers/`, `data/repositories/`.
- [ ] `XxxApiProvider` : appels via `ApiHttp`, lève `ApiHttpException` sur non-2xx
      (via `throwFor`) et sur corps illisible (`unusable: true`).
- [ ] `XxxLocalProvider` : `Box<X>` typée, ops granulaires (`put`/`putAll`/`get`/`delete`).
- [ ] Repository (lecture) : `readOnlineFirst`, renvoie `Either<Failure, Load<T>>`
      (valeur, date de réception, cause du repli).
- [ ] Écriture du cache après un succès serveur via `cacheQuietly` (son propre `try`).
- [ ] Repository (écriture) : politique choisie par écriture (§4.0) ; offline-first
      = online-first + file de sync sur erreur réseau.
- [ ] Lectures critiques de fraîcheur repérées et servies sans cache (§3.5).
- [ ] State layer : `fold` du `Either<Failure, T>` → états (aucun string-matching).
- [ ] Un test du helper couvre la politique de lecture.
