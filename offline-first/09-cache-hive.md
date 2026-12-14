# 9. Cache local — Hive (`LocalProvider`)

Le `LocalProvider` est le **spécialiste du stockage local** : il parle à **une
`Box<X>` Hive typée** et rien d'autre. Le Repository ne touche jamais Hive
directement (il passe par ce provider).

## 9.1 Modèle annoté + adapter généré

```dart
@HiveType(typeId: 1)
class Task extends Equatable {
  @HiveField(0) final int? id;
  @HiveField(1) final String title;
  @HiveField(2) final bool isCompleted;
  const Task({this.id, required this.title, this.isCompleted = false});
  @override List<Object?> get props => [id, title, isCompleted];
}
```

- `@HiveType(typeId)` : **unique dans toute l'app**.
- `@HiveField(index)` : **unique dans la classe**.
- Générer l'adapter : `dart run build_runner build`. Enregistrer au démarrage :
  `Hive.registerAdapter(TaskAdapter())` puis ouvrir la box.

## 9.2 Boîte typée + opérations granulaires (approche recommandée, 95%)

`Box<Task>` : la box n'accepte **que** des `Task` (sécurité de types). Ops
granulaires → chaque écriture n'affecte **qu'une entrée** (performant, scalable).

```dart
class TaskLocalProvider {
  static const _boxName = 'tasksBox';
  static const _fetchedKey = 'tasks.fetchedAt';
  Box<Task> get _box => Hive.box<Task>(_boxName);
  Box get _meta => Hive.box('cache_meta'); // box de réglages, cf. 9.3

  Future<void> openBox() async => Hive.openBox<Task>(_boxName);

  /// null = jamais lu depuis le serveur ; sinon la liste et sa date (cf. 03 §3.1).
  Received<List<Task>>? getAll() {
    final fetchedAt = DateTime.tryParse(_meta.get(_fetchedKey) as String? ?? '');
    if (fetchedAt == null) return null;
    return Received([
      for (final key in _box.keys)
        if (_readOrNull(key) case final t? when t.id == key) t, // clé et id concordent
    ], fetchedAt);
  }

  /// Une entrée illisible vaut absence (§9.5).
  Task? _readOrNull(Object key) {
    try {
      return _box.get(key);
    } catch (e, st) {
      reportError(e, st);
      return null;
    }
  }

  /// Écriture en masse (liste venue de l'API). Clé = id métier.
  Future<void> save(List<Task> tasks) async {
    await _box.putAll({for (final t in tasks) t.id!: t});
    await _meta.put(_fetchedKey, DateTime.now().toUtc().toIso8601String());
  }

  Future<void> put(Task t) async => _box.put(t.id, t);   // create/update
  Future<void> delete(int id) async => _box.delete(id);
  Future<void> clear() async {
    await _box.clear();
    await _meta.delete(_fetchedKey);
  }
}
```

**Distinguer « jamais lu » de « vide ».** Une box vide ne dit pas si le serveur a
répondu une liste vide ou si rien n'a jamais été lu. Le marqueur `fetchedAt` le
dit : sans lui, `getAll` rend `null` et la lecture hors ligne remonte un échec au
lieu d'un écran vide ([03](03-lecture-offline-first.md)). Il donne aussi la **date
de réception** que `Load<T>` remonte à l'écran.

**3 façons d'écrire** : `put(key, value)` (clé métier, la plus sûre — à
privilégier), `putAll(map)` (masse, ex. cache d'une liste API), `add(value)`
(clé auto-incrémentée — **à éviter** dès qu'on a un id métier : risque de
conflits).

## 9.3 Boîte non typée — réservée aux settings

`Box` (sans `<X>`) = tiroir fourre-tout. À réserver à une **box de config**
(`settings`) qui stocke des valeurs de types différents. À la lecture, vérifier
le type (`is`) si incertain.

## 9.4 Variante « Liste Complète » (Get-Modify-Put) — petites listes seulement

Stocker toute la `List<X>` sous **une seule clé**, cycle Get → Modify → Put.
Simple, mais **relit et réécrit toute la liste** à chaque modif.

```dart
Future<void> addTask(Task t) async {
  final box = Hive.box(_boxName);
  // Copie : on ne modifie jamais la liste lue dans la boîte.
  final list = [...(box.get(_key, defaultValue: <Task>[]) as List).cast<Task>()];
  list.add(t);
  await box.put(_key, list);
}
```

**Ne jamais modifier une liste lue dans une boîte.** Copier avant de trier ou
d'ajouter (`[...lue]`, `List.of(lue)`). La liste rendue peut être celle que la
boîte garde en mémoire, ou une liste non modifiable. Vécu (TinWin) : le tri d'une
liste non modifiable a levé, l'erreur était avalée, la lecture rendait `[]`, et
l'écriture suivante a effacé les autres lignes.

| Critère | Ops granulaires (9.2) | Liste complète (9.4) |
|---|---|---|
| Performance | ⭐⭐⭐⭐⭐ (1 entrée) | ⭐⭐ (toute la liste) |
| Scalabilité | ⭐⭐⭐⭐⭐ | ⭐ |
| Sécurité de types | ⭐⭐⭐⭐⭐ (`Box<X>`) | ⭐⭐ (`List<dynamic>` + cast) |
| Simplicité | ⭐⭐⭐ | ⭐⭐⭐⭐ |

**Verdict** : ops granulaires **95% du temps** (collections qui grandissent :
tâches, produits, messages…). « Liste complète » uniquement pour de **petites
listes stables** (favoris, 5-10 catégories perso).

## 9.5 Une entrée locale illisible vaut absence

La lecture du cache est **stricte et ne lève jamais**. Une entrée corrompue, une
valeur d'enum inconnue (écrite par une version plus récente de l'app), une clé qui
ne correspond pas à l'id de l'objet : l'entrée est **absente**, et l'incident part
au rapport d'erreur. Elle ne fait pas échouer toute la lecture.

```dart
// Enum : une valeur inconnue ne lève pas.
final status = TaskStatus.values.asNameMap()[raw]; // null si inconnue
```

Quand la valeur brute a de l'importance (à renvoyer au serveur telle quelle), on la
garde à côté plutôt que de la perdre.

**Pourquoi rattraper ici une `TypeError`**, alors que `toFailure` la relance
([02](02-reseau-et-erreurs.md) §2.4) : le stockage local est une **entrée de
l'extérieur**, comme une réponse d'API. Une forme inattendue y signale une donnée
abîmée, pas un défaut du code. La frontière est le `LocalProvider` : rien
d'illisible ne la franchit.

**Clé contrôlée.** Hive refuse une clé de plus de 255 octets en UTF-8. Une clé
construite à partir de données (identifiant, adresse) se vérifie ou se condense
(empreinte) avant l'écriture.

## 9.6 Ouvrir une boîte : reconstituable ou à garder

Une boîte ne s'ouvre pas de la même façon selon ce que coûte sa perte.

| Boîte | Exemples | Ouverture illisible |
|---|---|---|
| **Reconstituable** | cache d'une liste serveur | vider et rouvrir, puis rapport d'erreur |
| **À garder** | file de sync, brouillons, marque d'installation, données du compte | **jamais vidée** : l'échec remonte |

```dart
Future<Box<T>> openRebuildable<T>(String name) async {
  try {
    return await Hive.openBox<T>(name);
  } catch (e, st) {
    reportError(e, st);
    await Hive.deleteBoxFromDisk(name); // le serveur la reremplira
    return Hive.openBox<T>(name);
  }
}

// À garder : l'échec remonte, on ne détruit pas ce qui ne se retrouve pas.
Future<Box<T>> openPrecious<T>(String name) => Hive.openBox<T>(name);
```

Vider la file de sync pour « réparer » un démarrage efface des écritures que
l'utilisateur croit envoyées. Si le **disque** est inutilisable, l'app démarre sur
une boîte en mémoire (`Hive.openBox(name, bytes: Uint8List(0))`), le signale et le
rapporte : le démarrage ne plante jamais, et rien n'est détruit.

## 9.7 Un instantané cohérent = une entrée, une écriture

Ce qui doit rester **cohérent ensemble** s'écrit en **une seule entrée**, par un
seul `put` : plusieurs listes d'un même écran, des données et leur curseur de
pagination, des opérations et leur marque de progression.

```dart
// Non : deux écritures, un effacement de session peut passer entre les deux.
await _box.put('home.lists', lists);
await _box.put('home.cursor', cursor);

// Oui : une entrée. Aucun await entre la construction de l'instantané et le put.
await _box.put('home', HomeSnapshot(lists: lists, cursor: cursor));
```

Entre deux écritures séparées, une fin de session (§9.9) ou un arrêt de l'app peut
laisser un **morceau** : des listes sans curseur, ou un curseur qui pointe sur des
données effacées. Vécu (TinWin) : des opérations écrites puis leur curseur à part,
d'où des doublons au démarrage suivant.

## 9.8 Ce que le cache garde se choisit champ par champ

Le cache ne garde pas « la réponse » : il garde une **liste blanche** de champs,
déclarée dans le modèle local. Une API trop bavarde renvoie parfois ce qui n'a rien
à faire sur le disque du téléphone : coordonnées bancaires, secrets, données d'un
autre utilisateur.

- Les champs **sensibles** restent **en mémoire seulement** : ni dans la boîte, ni
  dans les `props`, ni dans le `toString` (qui finissent dans les journaux).
- Un **test** prouve que rien d'autre n'est écrit :

```dart
test('le cache ne garde que les champs prévus', () {
  final stored = Account.fromApi(apiJsonComplet).toCacheMap();
  expect(stored.keys, unorderedEquals(['id', 'name', 'status', 'updatedAt']));
});
```

Chiffrer une boîte ne dispense pas de cette règle : la meilleure protection d'une
donnée sensible est de **ne pas la garder**.

**Astuce de format.** Un cache écrit avec les **clés de l'API** (`toCacheMap` qui
reprend les noms de l'API, relu par le même décodage tolérant que la réponse)
n'exige aucune migration quand un champ s'ajoute : l'ancienne entrée se relit, le
champ manquant prend sa valeur par défaut.

## 9.9 Fin de session : un seul point d'effacement

**Un seul service** efface les données du compte, et annonce ensuite un événement
(`dataErased`). Chaque nouvelle boîte du compte s'y inscrit à sa création.

```dart
class AccountDataEraser {
  final _erased = StreamController<void>.broadcast();
  final List<Future<void> Function()> _wipers = [];

  Stream<void> get dataErased => _erased.stream;
  void register(Future<void> Function() wipe) => _wipers.add(wipe);

  Future<void> eraseAll() async {
    for (final wipe in _wipers) {
      await cacheQuietly(wipe); // un échec n'arrête pas les autres
    }
    _erased.add(null);
  }
}
```

- **Toutes** les fins de session y passent : déconnexion, déconnexion avec
  sauvegarde, renouvellement du jeton refusé, changement de compte ou de locataire.
  Un chemin qui efface « à la main » finit par en oublier une boîte.
- L'**état en mémoire** (cubits, providers, contrôleurs) se remet à zéro sur
  **cet événement**, pas sur l'état d'authentification : celui-ci n'est pas émis
  sur tous les chemins, et l'écran suivant afficherait l'ancien compte.
- L'effacement couvre aussi les **fichiers téléchargés** et les copies tenues par
  les greffons (images en cache, documents).

## 9.10 Classer chaque clé locale

À la création d'une clé ou d'une boîte, décider sa classe. Elle dit ce que la
sauvegarde emporte et ce que la fin de session efface.

| Classe | Exemples | Sauvegardée | Effacée en fin de session |
|---|---|---|---|
| **Donnée du compte** | cache serveur, brouillons, file de sync | oui | oui |
| **État d'affichage du compte** | filtre choisi, dernier onglet, position de lecture | non | oui |
| **Réglage global** | langue, thème, marque d'installation | non | non |

Une clé sans classe est un bug en attente : soit elle survit à la déconnexion et
montre l'ancien compte, soit elle est effacée alors qu'elle valait pour tous.

**Un drapeau effaçable ne garantit pas « une seule fois ».** La déconnexion ou la
réinstallation le vide. Pour un parcours à ne jouer qu'une fois : un paramètre de
navigation posé par le seul chemin concerné, ou une donnée du serveur. Une lecture
asynchrone qui décide d'un écran a **trois** états : inconnu, oui, non.

## 9.11 Intégration Repository

Le `LocalProvider` fournit `getAll` / `save` / `put` / `delete` au Repository,
qui les branche sur [`readOnlineFirst`](03-lecture-offline-first.md) :
`readLocal: local.getAll`, `cache: local.save`. Le provider renvoie des
**modèles**, jamais de types Hive.
