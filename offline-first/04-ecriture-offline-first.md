# 4. Écriture offline-first

Une écriture doit marcher **online ET offline**, avec le **même résultat visible**,
et se synchroniser sans doublon ni perte. Le Repository orchestre `remote` +
`local` + la file de sync.

## 4.0 Choisir la politique de chaque écriture

L'offline-first est la politique **par défaut**, pas une loi. Avant chaque écriture,
trois questions :

1. Le serveur peut-il **annuler ou contester** l'effet (refus, validation, modération) ?
2. L'écriture **engage-t-elle de l'argent** (paiement, demande de paiement, annulation) ?
3. L'effet dépend-il d'un **état que le serveur recalcule** (solde, statut, compteur) ?

Une seule réponse « oui » : l'écriture est **en ligne seulement**.

| Situation | Comportement | Retour |
|---|---|---|
| En ligne + succès | `remote.xxx` → `local.save` | `Right(x)` |
| Hors ligne ou erreur réseau | **rien** : ni effet optimiste, ni file | `Left(NetworkFailure)` |
| En ligne, 4xx/5xx | rien | `Left(Failure)` |

L'écran le dit (« connexion nécessaire pour … ») au lieu d'afficher un effet que le
serveur pourrait démentir. Exemples validés : demande de paiement et son annulation,
modification du profil, ajout d'un dépôt, marquage « lu ».

C'est le pendant, côté écriture, de la lecture critique de fraîcheur
([03](03-lecture-offline-first.md) §3.5).

## 4.1 Politique (écriture offline-first)

| Situation | Comportement | Retour |
|---|---|---|
| En ligne + succès | `remote.createX` → `local.save` | `Right(x)` |
| En ligne, **erreur réseau** | effet local optimiste + **file de sync** (si le serveur tolère le rejeu) | `Right(x)` |
| En ligne, **4xx/5xx** | rien (pas de fallback) | `Left(Failure)` |
| Hors ligne | effet local optimiste + file de sync | `Right(x)` |

La file suppose que le serveur **tolère le rejeu** : après une erreur réseau, il a
peut-être déjà reçu l'écriture. S'il créerait un doublon, l'issue est **incertaine**
et rien n'est renvoyé automatiquement ([06](06-file-de-sync.md) §6.6.1). Cela vaut
aussi pour une écriture en ligne seulement (§4.0).

## 4.2 Squelette

```dart
Future<Either<Failure, X>> createX(X input, {bool isReplay = false}) async {
  try {
    // Au rejeu, on tente toujours l'appel (06 §6.3).
    if (isReplay || await connectivity.checkConnection()) {
      try {
        final created = await remote.createX(input); // lève ApiHttpException sur non-2xx
        await cacheQuietly(() => local.save(created)); // cf. 03 §3.2
        return Right(created);
      } catch (e, st) {
        if (isNetworkError(e)) {
          if (isReplay) return Left(const NetworkFailure()); // replay : laisser pending
          return _createXOffline(input);
        }
        return Left(toFailure(e, st)); // 4xx/5xx : erreur métier, pas de fallback
      }
    }
    return _createXOffline(input);
  } catch (e, st) {
    return Left(toFailure(e, st));
  }
}

Future<Either<Failure, X>> _createXOffline(X input) async {
  // 1) Valider comme le backend (sinon on enfile une op qui sera rejetée).
  // 2) Générer un id local (uuid).
  // Sous le verrou partagé avec la relecture (06 §6.2), dans cet ordre :
  // 3) Enfiler une op de sync (SyncXxx).
  // 4) Effet local optimiste : local.save(x) (+ effets liés, ex. décrément stock).
}
```

## 4.3 Règles clés

- **`isReplay`** : au rejeu de la file, l'op existe déjà → ne pas la ré-enfiler
  ni recréer offline (sinon doublon). Tenter l'appel même si l'app se croit
  hors ligne, et renvoyer un `NetworkFailure` pour la laisser « pending ».
- **Validation offline = validation backend**, pour les règles de **forme**
  seulement (champ requis, format, borne) → ne pas enfiler une op qui échouera à la sync et
  « disparaîtra » au refresh.
- **Effets idempotents / valeurs absolues** (`stock = X` plutôt que `+= n`) → le
  rejeu multiple donne le même résultat.
- **Le succès serveur prime sur le cache** : une fois l'écriture faite côté
  serveur, un échec de `local.save` est journalisé (`cacheQuietly`) et le
  Repository rend `Right`. Sinon l'app annonce un échec, l'utilisateur recommence,
  et le serveur reçoit un **doublon**.
- **Parité** : l'effet local optimiste produit le **même état** que le retour
  serveur.

**Le téléphone ne juge jamais une règle de temps ou d'état.** Expiration d'une
tentative, quota, stock partagé : hors ligne, la saisie est gardée et l'envoi
tranche. Quand le serveur répond « plus rien en cours », la copie locale s'efface
sur **toutes** les branches.

## 4.4 Après une écriture, prévenir ce qui en dépend

Le Repository qui écrit **oublie les caches touchés**, puis émet un flux `changes` ;
les états concernés se relisent.

- Oublier **seulement après la confirmation du serveur**. Après une écriture hors
  ligne, ne rien effacer : la copie est peut-être la seule. Les écrans dépendants
  montrent l'ancienne valeur jusqu'à la synchronisation.
- **Jamais d'émission depuis un effacement de session** ([09](09-cache-hive.md)
  §9.9) : les états se reliraient sur une session morte.
