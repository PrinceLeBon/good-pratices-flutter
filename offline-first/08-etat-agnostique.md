# 8. État agnostique du state management

Le Repository renvoie un **résultat en Dart pur** — `Either<Failure, T>` — et
n'importe **jamais** `flutter_bloc`, `get`, `riverpod`… La couche d'état est un
**adaptateur mince** qui mappe ce résultat vers ses propres états.

> Un seul contrat, N adaptateurs → tu changes de state management sans toucher au
> Repository ni aux providers.

## 8.1 Le contrat

```dart
// Repository — aucune dépendance à un state manager.
Future<Either<Failure, Load<List<Aliment>>>> getAliments();
```

Une lecture rend un `Load<T>` ([03](03-lecture-offline-first.md) §3.2) : la valeur,
sa date de réception, et `staleBecause` quand elle vient du cache. L'état garde
cette information pour afficher un bandeau (« hors ligne, données du 3 décembre »).

Réaction fine possible grâce au `Failure` typé (cf. [02](02-reseau-et-erreurs.md)) :
`AuthFailure` → reconnexion, `ForbiddenFailure` → message « accès refusé » sans
toucher à la session, `NetworkFailure` → bandeau hors-ligne, etc.

`Failure` étant scellé, un `switch` qui liste tous les cas sans `_` est vérifié par
le compilateur : ajouter un type de `Failure` signale chaque écran qui ne le traite
pas. Le joker `_` reste permis quand un défaut commun est voulu, jamais pour
traduire un échec en texte ([02](02-reseau-et-erreurs.md) §2.4). Avec un
`Result<T>` ([05](05-conventions.md)), on `switch` sur `Ok` / `Err` au lieu du `fold`.

## 8.2 Cubit (flutter_bloc)

```dart
sealed class AlimentState {}
class AlimentLoading extends AlimentState {}
class AlimentLoaded  extends AlimentState {
  final List<Aliment> items;
  final DateTime? staleSince; // non null : copie locale, afficher un bandeau
  final String? refreshError; // rafraîchissement raté, l'écran reste (03 §3.7)
  AlimentLoaded(this.items, {this.staleSince, this.refreshError});
}
class AlimentNeedLogin extends AlimentState {}
class AlimentError   extends AlimentState { final String message; AlimentError(this.message); }

class AlimentCubit extends Cubit<AlimentState> {
  final AlimentRepository repo;
  AlimentCubit(this.repo) : super(AlimentLoading());

  int _generation = 0;

  Future<void> load() async {
    final generation = ++_generation;
    if (state is! AlimentLoaded) emit(AlimentLoading());
    final res = await repo.getAliments();
    if (isClosed || generation != _generation) return; // réponse périmée
    res.fold(
      (f) {
        final shown = state;
        switch (f) {
          case AuthFailure(): // 401 avec jeton courant seulement
            emit(AlimentNeedLogin());
          case NetworkFailure() || ServerFailure() when shown is AlimentLoaded:
            emit(AlimentLoaded(shown.items,
                staleSince: shown.staleSince, refreshError: f.message));
          case _:
            emit(AlimentError(f.message));
        }
      },
      (load) => emit(AlimentLoaded(load.value,
          staleSince: load.isStale ? load.receivedAt : null)),
    );
  }
}
```

**Garde de génération.** Tout état qui lance des lectures concurrentes (liste
paginée, recherche, « Réessayer », lectures parallèles) compte ses demandes et
**jette** la réponse d'une génération ancienne.

- Une liste paginée relue relit **autant d'éléments qu'affichés** et dédoublonne
  par id.
- Après un événement qui change le serveur, partir d'une lecture **neuve**, sans
  rejoindre celle déjà en vol.

## 8.3 GetX

```dart
class AlimentController extends GetxController {
  final AlimentRepository repo;
  AlimentController(this.repo);

  final items = <Aliment>[].obs;
  final error = RxnString();

  Future<void> load() async {
    final res = await repo.getAliments();
    res.fold(
      (f) => error.value = f.message,
      (load) { error.value = null; items.assignAll(load.value); },
    );
  }
}
```

## 8.4 Riverpod

```dart
final alimentsProvider = FutureProvider<Load<List<Aliment>>>((ref) async {
  final res = await ref.read(alimentRepoProvider).getAliments();
  return res.fold((f) => throw f, (load) => load); // AsyncError(Failure) sinon
});
```

## 8.5 ChangeNotifier / `provider`

```dart
class AlimentNotifier extends ChangeNotifier {
  final AlimentRepository repo;
  AlimentNotifier(this.repo);

  List<Aliment> items = [];
  String? error;

  Future<void> load() async {
    final res = await repo.getAliments();
    res.fold((f) => error = f.message, (load) { error = null; items = load.value; });
    notifyListeners();
  }
}
```

## 8.6 Règle d'or

- Le state layer **ne fait aucun string-matching** d'erreur : il `switch` sur le
  type de `Failure`.
- Aucune logique offline/online dans le state layer — tout est dans le Repository.
- Changer de state manager = réécrire **seulement** l'adaptateur.

## 8.7 Un état créé avant la connexion suit la session

Un état créé pour un visiteur garde ses services de visiteur après la connexion. Il
**écoute la session** et adopte le nouveau compte. Filtrer l'écoute sur l'**id et les
droits**, pas sur l'objet session, qui peut être réémis à l'identique.

Cela vaut pour la **connexion**. La **fin** de session passe toujours par l'événement
d'effacement ([09](09-cache-hive.md) §9.9), jamais par l'état d'authentification.

## 8.8 Deux actions enchaînées se décident dans l'état

Quand une **action de l'utilisateur** en entraîne une autre selon son issue, l'état
les enchaîne, et la seconde reste publique :

```dart
emit(issue);
if (issue is Voulu) await suite();
```

Le Repository garde **une opération métier par méthode**. La mise en file et
l'écriture locale d'une même saisie sont une seule opération : elles restent dans le
Repository ([06](06-file-de-sync.md) §6.2).

## 8.9 Ne rien décider tant que la session est inconnue

Au démarrage, l'état de session vaut **« inconnu »** tant que la restauration n'est
pas finie. Une garde de page attend la sortie de cet état avant de rediriger vers la
connexion.

La restauration lit le **stockage local** et n'attend **jamais** le réseau : sinon
l'app reste bloquée hors ligne. Une session révoquée se découvre au premier appel
(401 avec le jeton courant).

## 8.10 Temps réel et réponse HTTP : fusionner par identifiant

Le serveur publie souvent sur le canal temps réel **avant** de répondre à l'envoi :
l'événement précède alors la réponse. Tout ajout, d'où qu'il vienne, passe par une
seule fusion **par identifiant**, jamais par le texte, correcte dans les deux ordres.

```dart
List<Message> appendOnce(List<Message> thread, Message message) =>
    thread.any((m) => m.id == message.id) ? thread : [...thread, message];
```

- L'événement du canal **et** la réponse de l'envoi appellent `appendOnce`.
- Un message optimiste, encore sans identifiant serveur, est **retiré** quand la
  réponse arrive, dans la même mise à jour que la fusion.
- L'objet reçu en direct est parfois incomplet (sans son auteur, par exemple) : le
  relire avant de l'afficher comme complet.
- Test : événement avant la réponse, puis après : un seul élément dans les deux cas.
