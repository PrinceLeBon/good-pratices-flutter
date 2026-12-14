# 10. Observabilité : ce qui remonte, et d'où

Un modèle offline-first **cache les pannes** : le repli sur le cache rend un succès,
et un refus du serveur ne lève rien tout seul. Sans rapport d'erreur, le seul signal
est un utilisateur qui téléphone.

## 10.1 Une seule table erreur → `Failure` → rapport

`toFailure` ([02](02-reseau-et-erreurs.md) §2.4) reste la seule table. Le rapport se
branche **à côté**, en un seul point :

```dart
typedef ErrorReporter = void Function(Object error, StackTrace stack);

/// Seul point de remontée d'un échec de Repository.
Failure toFailureAndReport(Object e, StackTrace st,
    {ErrorReporter report = reportError}) {
  final failure = toFailure(e, st); // une Error est relancée ici, avec sa pile
  try {
    report(e, st); // l'erreur d'origine : le filtre juge son type (§10.3)
  } catch (_) {
    // Le rapport d'erreur ne doit jamais faire échouer l'appel.
  }
  return failure;
}
```

`readOnlineFirst` s'en sert, ainsi que deux helpers pour le reste :

```dart
Future<Either<Failure, T>> attempt<T>(Future<T> Function() body) async {
  try {
    return Right(await body());
  } catch (e, st) {
    return Left(toFailureAndReport(e, st));
  }
}

Either<Failure, T> attemptSync<T>(T Function() body) {
  try {
    return Right(body());
  } catch (e, st) {
    return Left(toFailureAndReport(e, st));
  }
}
```

- **Toute méthode publique d'un Repository rend un `Either`**, même locale ou
  synchrone, par ces helpers. Aucun `catch` maison ne convertit à côté.
- **Une erreur ne remonte qu'une fois.** Un échec recalculé à partir d'une erreur
  déjà remontée (par exemple relire la cause d'un repli) passe par `toFailure` seul.

## 10.2 Un repli est un événement

Une lecture servie depuis le cache après un 5xx est un incident serveur, même si
l'écran est rempli. Elle passe par `toFailureAndReport` comme un échec. Après une
panne réseau elle y passe aussi, et le filtre l'écarte : un utilisateur hors
couverture est une situation **normale**.

## 10.3 Sources et tests

- `grep -r "report(" lib/**/repositories` : aucun appel hors des helpers.
- Test : un 5xx avec copie locale rend `Right` **et** appelle le rapport une fois.
