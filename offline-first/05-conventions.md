# 5. Conventions

## 5.1 Contrat de retour = `Either<Failure, T>`

- `Either` (dartz) : `Left` = **`Failure` typé** (cf. [02](02-reseau-et-erreurs.md)),
  `Right` = succès.
- Le **provider lève** (`ApiHttpException`) ; le **Repository transforme** en
  `Either<Failure, T>` (via `toFailure`).
- Une **lecture** rend `Either<Failure, Load<T>>` : la valeur, sa date de réception
  et, si elle vient du cache, l'échec qui a causé le repli ([03](03-lecture-offline-first.md) §3.2).
- En test, comparer le **contenu** (`getOrElse`), pas l'objet `Right`.

**Forme équivalente acceptée : `Result<T>` scellé.** Un projet peut remplacer
`Either` par un type Dart 3 sans dépendance :

```dart
sealed class Result<T> { const Result(); }
final class Ok<T>  extends Result<T> { const Ok(this.value);    final T value; }
final class Err<T> extends Result<T> { const Err(this.failure); final Failure failure; }
```

Les deux formes portent le même `Failure` scellé ; seul l'emballage change. Un
projet choisit l'une et s'y tient, il ne les mélange pas.

**Interdit : `Either<String, T>`.** Le texte d'erreur ne se prête à aucune réaction
par type. Dans un projet qui l'utilise encore, le code neuf rend un `Failure`, et
l'existant migre une fonctionnalité à la fois selon le §5.4 : introduire `Failure`
et `toFailure`, passer les dépôts d'une fonctionnalité et leurs appelants, puis
retirer l'ancienne signature.

## 5.2 Commentaires : minimal, « pourquoi » seulement

- **Garder** : le *pourquoi* non évident (repli 5xx, `on ApiHttpException { rethrow }`,
  déplier un `Either`).
- **Supprimer** : la narration qui redit la signature (« Récupérer tous les X »
  au-dessus de `getX`).
- Pas de code commenté laissé en place (`//log.i(...)`).

## 5.3 DRY / source unique

La politique vit à **un seul endroit** : `readOnlineFirst`, `isNetworkError`,
`ApiHttpException`, `Failure`. Aucune copie locale. Vérifs :

```
grep -r "_isNetworkError"            → 1 seul endroit
grep -r "class ApiHttpException"        → 1 seul endroit
grep -r "contains('SocketException')" → aucun (utiliser isNetworkError)
```

**Faire tenir les couches par un test (conseillé).** Un test lit les sources et
échoue si un état ou un écran importe le client HTTP, si un Repository importe le
moteur de stockage, ou si un de ses types paraît dans une signature publique. Il
remplace des vérifications à la main que personne ne relance.

## 5.4 Migration progressive (pas de big-bang)

Cette démarche vaut pour toute mise en conformité, y compris le passage de
`Either<String, T>` à `Either<Failure, T>`.

1. **Expand** — créer les helpers partagés + tests, migrer 1-2 cas pilotes.
   Quand la persistance vit dans de grandes classes statiques, un nouveau cache
   prend sa propre classe `XxxLocalProvider` ([09](09-cache-hive.md) : boîte typée
   ou JSON, ouverture protégée) au lieu de grossir l'existant.
2. **Migrate** — migrer les lectures visibles (listes + pull-to-refresh), par lots.
3. **Contract** : dédupliquer, harmoniser les providers (lever `ApiHttpException`).

Chaque étape = un commit isolé, `analyze` + tests verts.

## 5.5 Tests

- **Builders/calculs purs** (agrégations, fiches) : testés sans Hive ni réseau.
- **`readOnlineFirst`** : un test couvre succès / réseau / 5xx / 4xx / offline
  pour **tous** les repos.
- Faux `ConnectivityService` (override `checkConnection`), pas de vrai plugin.

## 5.6 Dates

- Dates « jour » en **UTC minuit** ; comparaison via une **clé de jour canonique**
  (`année*10000 + mois*100 + jour`).
- Tri des listes cache par `createdAt` **parsé en DateTime** (robuste aux fuseaux),
  tiebreaker `id`.
