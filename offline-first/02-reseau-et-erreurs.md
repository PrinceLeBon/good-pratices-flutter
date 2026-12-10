# 2. Réseau, erreurs & `Failure`

Trois niveaux : le **client HTTP** (timeout), l'**exception HTTP typée** (côté
provider), et la **taxonomie `Failure`** (contrat Repository → State).

## 2.1 Un seul client HTTP avec timeout — `ApiHttp`

**Tous** les appels passent par un client unique avec **timeout**. Sinon, quand
l'interface est up mais le serveur injoignable, l'appel pend jusqu'au timeout TCP
de l'OS et **gèle l'UI**.

```dart
import 'package:http/http.dart' as http;

class ApiHttp {
  ApiHttp._();
  static const Duration defaultTimeout = Duration(seconds: 10);

  static Future<http.Response> get(Uri url,
          {Map<String, String>? headers, Duration? timeout}) =>
      http.get(url, headers: headers).timeout(timeout ?? defaultTimeout);
  // post, put, patch, delete : idem.
}
```

## 2.2 Exception HTTP typée — `ApiHttpException` (côté provider)

Le provider lève **cette** classe sur non-2xx : elle porte le **code HTTP**, le
**code métier** de l'enveloppe s'il existe, et les **noms** des champs refusés.

```dart
class ApiHttpException implements Exception {
  final int statusCode;
  final String message;      // écrit par l'app, jamais le corps de la réponse
  final String? errorCode;   // code métier de l'enveloppe (ex. 'QUOTA_REACHED')
  final List<String> fields; // noms des champs refusés, jamais leurs valeurs
  final bool withCurrentToken; // l'appel portait le jeton de la session courante
  ApiHttpException({
    required this.statusCode,
    required this.message,
    this.errorCode,
    this.fields = const [],
    this.withCurrentToken = false,
  });

  bool get isServerError => statusCode >= 500 && statusCode < 600;
  bool get isClientError => statusCode >= 400 && statusCode < 500;

  @override
  String toString() => 'ApiHttpException: $message (Status Code: $statusCode)';
}
```

Provider (lecture) :

```dart
Future<List<Aliment>> getAliments(String fermeId, String token) async {
  final res = await ApiHttp.get(Uri.parse('$_baseUrl/$fermeId'),
      headers: {'Authorization': 'Bearer $token'});
  if (res.statusCode >= 200 && res.statusCode < 300) {
    return (json.decode(res.body) as List).map((e) => Aliment.fromMap(e)).toList();
  }
  throw ApiHttpException(
    statusCode: res.statusCode,
    message: 'Failed to load aliments',
    errorCode: readErrorCode(res.body),  // ex. json['code']
    fields: readFieldNames(res.body),    // ex. (json['errors'] as Map).keys
  );
}
```

**Jamais le corps de la réponse.** L'exception finit dans les journaux et le
rapport d'erreur. Or un corps peut porter un jeton, et une réponse de validation
peut renvoyer la saisie : vécu (Teddy), un mot de passe en clair. Même règle pour
le message d'une `FormatException`, qui cite le texte qu'elle n'a pas su lire. On
garde le **statut**, le **code métier** et les **noms** des champs : c'est ce qui
sert au diagnostic (« le champ `phone` est refusé »), sans aucune valeur saisie.

**`withCurrentToken`** vaut vrai si la requête portait un jeton **et** que ce jeton
est encore celui de la session quand la réponse arrive. Le client qui ajoute
l'en-tête `Authorization` le calcule (`sent != null && sent == session.currentToken`).
Il ne garde jamais le jeton lui-même dans l'exception.

**Piège du `catch` qui écrase le type** : rattraper d'abord `ApiHttpException`.

```dart
try { ... } on ApiHttpException { rethrow; } catch (e) { throw Exception('Réseau: $e'); }
```

**Interdits** : `throw Exception('Failed: ${res.body}')` (perd le code) ; classe
`ApiHttpException` dupliquée.

**Pourquoi `ApiHttpException` et pas `HttpException`.** `dart:io` exporte déjà une
`HttpException`. Avec le même nom, un `is HttpException` peut viser la mauvaise
classe sans erreur de compilation. Vécu (TinWin) : un filtre de rapport d'erreur
testait le type de `dart:io` et triait mal les 5xx de l'app.

## 2.3 Détection réseau — `isNetworkError`

Une **seule** fonction, jamais recopiée, jamais de `.contains('SocketException')`.

```dart
bool isNetworkError(Object e) {
  final m = e.toString().toLowerCase();
  return m.contains('failed host lookup') || m.contains('network') ||
      m.contains('connection') || m.contains('socket') ||
      m.contains('timeout') || m.contains('unreachable') ||
      m.contains('no address associated');
}
```

## 2.4 Taxonomie `Failure` (contrat Repository → State)

Le Repository ne renvoie **jamais** un `String` d'erreur nu (le state layer
devrait faire du string-matching). Il renvoie un **`Failure` typé** — petit,
4-5 cas :

```dart
sealed class Failure {
  final String message;
  const Failure(this.message);
}
class NetworkFailure extends Failure { const NetworkFailure([super.m = 'Pas de connexion']); }
class ServerFailure  extends Failure { final int? code; const ServerFailure(super.m, {this.code}); } // 5xx
class AuthFailure      extends Failure { const AuthFailure([super.m = 'Session expirée']); }    // 401 + jeton courant
class ForbiddenFailure extends Failure { const ForbiddenFailure([super.m = 'Accès refusé']); }  // 403
class ClientFailure  extends Failure { final int? code; const ClientFailure(super.m, {this.code}); } // autres 4xx
class CacheFailure   extends Failure { const CacheFailure([super.m = 'Erreur locale']); }
class UnknownFailure extends Failure { const UnknownFailure(super.m); }
```

**Pourquoi `sealed`.** Un `switch` sur un `Failure` scellé est vérifié par le
compilateur : un cas oublié ne compile pas. C'est ce qui permet au state layer de
**réagir par type** ([08](08-etat-agnostique.md)). Un `Either<String, T>` l'empêche :
le `fold` ne reçoit qu'un texte, et plus aucun code ne peut distinguer une panne
réseau d'une session expirée.

**Mapping erreur → `Failure`** (fait dans le Repository / `readOnlineFirst`) :

```dart
Failure toFailure(Object e) {
  if (isNetworkError(e)) return const NetworkFailure();
  if (e is ApiHttpException) {
    if (e.statusCode == 401) {
      return e.withCurrentToken
          ? AuthFailure(e.message)                  // session expirée
          : ClientFailure(e.message, code: 401);    // identifiants, ou session déjà fermée
    }
    if (e.isServerError) return ServerFailure(e.message, code: e.statusCode);
    if (e.statusCode == 403) return ForbiddenFailure(e.message);
    if (e.isClientError) return ClientFailure(e.message, code: e.statusCode);
  }
  return UnknownFailure(e.toString());
}
```

**401 et 403 ne disent pas la même chose.**

- **403** : le serveur connaît l'utilisateur et lui refuse ce droit. La session
  reste valide. La déconnecter lui ferait perdre sa session pour un simple refus.
- **401 avec le jeton courant** : la session a expiré, c'est le seul cas qui mène à
  la reconnexion.
- **401 sans jeton** : la connexion elle-même est refusée (identifiants faux). C'est
  une erreur de saisie, affichée sur l'écran de connexion.
- **401 avec un jeton qui n'est plus courant** : la réponse arrive après une
  déconnexion ou un renouvellement du jeton. Elle ne déclenche aucune déconnexion.

> `Failure.message` donne toujours un texte affichable → l'affichage simple reste
> trivial, tout en permettant au state layer de **réagir par type** (voir
> [08](08-etat-agnostique.md)).

## 2.5 Les 3 couches de détection réseau

1. **Check interface** (`connectivity_plus`) — rapide, mais peut mentir.
2. **Tenter l'appel + timeout** (`ApiHttp`) — le signal fiable.
3. **Sonde serveur** (ping court) — uniquement à la reconnexion (voir [07](07-connectivite.md)).
