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
  ApiHttp({http.Client? client, this.timeout = const Duration(seconds: 10)})
      : _client = client ?? http.Client();
  final http.Client _client;
  final Duration timeout;

  Future<http.Response> get(Uri url,
          {Map<String, String>? headers, Duration? timeout}) =>
      _client.get(url, headers: headers).timeout(timeout ?? this.timeout);
  // post, put, patch, delete : idem.
}
```

**Une instance unique, injectée** (`api`), plutôt que des méthodes statiques :

- multi-locataire : l'adresse et le jeton changent **ensemble**, par un seul appel
  (`useTarget(url, token)`), jamais par deux affectations séparées ;
- tests : on injecte un faux client et un délai de 20 ms ;
- un champ statique créé au premier appel ne se double que pour le premier test
  d'un fichier.

**Un délai par usage.** Valeurs de départ :

| Usage | Délai |
|---|---|
| Lecture | 10 s |
| Écriture | 30 s (coupée trop tôt, son issue devient incertaine, [06](06-file-de-sync.md) §6.6.1) |
| Démarrage, **si une copie locale existe** | 5 s |
| Envoi de fichier | 2 min |

`post`, `put`, `patch` et `delete` prennent donc 30 s par défaut.

## 2.2 Exception HTTP typée : `ApiHttpException` (côté provider)

Le provider lève **cette** classe sur non-2xx : elle porte le **code HTTP**, le
**code métier** de l'enveloppe s'il existe, et les **noms** des champs refusés.

```dart
class ApiHttpException implements Exception {
  final int statusCode;
  final String message;      // écrit par l'app, jamais le corps de la réponse
  final String? errorCode;   // code métier de l'enveloppe (ex. 'QUOTA_REACHED')
  final List<String> fields; // noms des champs refusés, jamais leurs valeurs
  final bool withCurrentToken; // l'appel portait le jeton de la session courante
  final bool unusable;         // réponse inexploitable (§2.2.1)
  ApiHttpException({
    required this.statusCode,
    required this.message,
    this.errorCode,
    this.fields = const [],
    this.withCurrentToken = false,
    this.unusable = false,
  });

  bool get isServerError => unusable || (statusCode >= 500 && statusCode < 600);
  bool get isClientError => statusCode >= 400 && statusCode < 500;

  @override
  String toString() => 'ApiHttpException: $message (Status Code: $statusCode)';
}
```

Provider (lecture) :

```dart
Future<List<Aliment>> getAliments(String fermeId, String token) async {
  final res = await api.get(Uri.parse('$_baseUrl/$fermeId'),
      headers: {'Authorization': 'Bearer $token'});
  if (res.statusCode < 200 || res.statusCode >= 300) {
    throwFor(res, 'Failed to load aliments',
        withCurrentToken: token == session.currentToken); // §2.2.1
  }
  try {
    return (json.decode(res.body) as List)
        .map((e) => Aliment.fromMap(e as Map<String, dynamic>))
        .toList();
  } on Object {
    // Forme inattendue : panne serveur, pas un bug de l'app (§2.2.1).
    throw ApiHttpException(
        statusCode: res.statusCode, message: 'Réponse illisible', unusable: true);
  }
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

### 2.2.1 Réponse inexploitable : une panne passagère

Une réponse que l'app ne sait pas lire est une **panne côté serveur**, quel que
soit son statut : page HTML, portail captif d'un wifi public, corps non JSON, JSON
d'une autre forme que prévu, 2xx au corps illisible. Elle lève une
`ApiHttpException` avec `unusable: true`, que `isServerError` range avec les 5xx :
la lecture sert le cache, et le filtre du rapport d'erreur l'écarte.

Sans cette règle, un portail captif qui répond 403 en HTML passe pour un refus de
droit, voire une session expirée.

Seul un **401 avec le jeton courant** passe avant : c'est une vraie fin de session,
même si le corps est illisible. D'où un point unique qui construit l'exception :

```dart
Never throwFor(http.Response res, String message, {required bool withCurrentToken}) {
  if (res.statusCode == 401 && withCurrentToken) {
    throw ApiHttpException(statusCode: 401, message: message, withCurrentToken: true);
  }
  final body = tryDecodeJson(res.body); // null si ce n'est pas du JSON
  if (body is! Map<String, dynamic>) {
    throw ApiHttpException(statusCode: res.statusCode, message: message, unusable: true);
  }
  throw ApiHttpException(
    statusCode: res.statusCode,
    message: message,
    errorCode: body['code'] as String?,
    fields: readFieldNames(body),
  );
}
```

Côté succès, le décodage d'un 2xx est protégé de la même façon : une erreur de
lecture (`FormatException`, ou `TypeError` d'un cast sur une forme inattendue)
devient `ApiHttpException(unusable: true)` **dans le provider**, avant d'atteindre
`toFailure` (§2.4).

Pour un fichier, la nature se juge aux **octets**, pas à l'en-tête `content-type` :
un PDF commence par `%PDF`. Une page HTML servie en `application/pdf` est une
réponse inexploitable.

**Piège du `catch` qui écrase le type** : rattraper d'abord `ApiHttpException`.

```dart
try { ... } on ApiHttpException { rethrow; } on Exception catch (e) { throw Exception('Réseau: $e'); }
```

**Interdits** : `throw Exception('Failed: ${res.body}')` (perd le code) ; classe
`ApiHttpException` dupliquée.

**Pourquoi `ApiHttpException` et pas `HttpException`.** `dart:io` exporte déjà une
`HttpException`. Avec le même nom, un `is HttpException` peut viser la mauvaise
classe sans erreur de compilation. Vécu (TinWin) : un filtre de rapport d'erreur
testait le type de `dart:io` et triait mal les 5xx de l'app.

## 2.3 Détection réseau — `isNetworkError`

Une **seule** fonction, jamais recopiée, qui juge par le **type**, jamais par le
texte du message.

```dart
bool isNetworkError(Object e) =>
    e is SocketException ||
    e is TimeoutException ||
    e is HandshakeException ||
    e is http.ClientException;
```

- **Jamais `IOException`** : trop large, un échec de fichier local n'est pas une
  coupure.
- **Jamais le texte** : une `FormatException` de `jsonDecode` cite le corps reçu,
  qui peut contenir « network » ou « connection ».
- `(a, b).wait` lève `ParallelWaitError`, que la fonction ne reconnaît pas : lancer
  les futurs, `Future.wait([...], eagerError: true)` sur une liste, puis attendre
  chacun.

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
class ServerFailure  extends Failure { // 5xx
  final int? statusCode; final String? code;
  const ServerFailure(super.m, {this.statusCode, this.code});
}
class AuthFailure      extends Failure { const AuthFailure([super.m = 'Session expirée']); }    // 401 + jeton courant
class ForbiddenFailure extends Failure { // 403
  final String? code;
  const ForbiddenFailure([super.m = 'Accès refusé', this.code]);
}
class ClientFailure  extends Failure { // autres 4xx
  final int? statusCode; final String? code;
  const ClientFailure(super.m, {this.statusCode, this.code});
}
class CacheFailure   extends Failure { const CacheFailure([super.m = 'Erreur locale']); }
class UnknownFailure extends Failure { const UnknownFailure(super.m); }
```

**`statusCode` et `code` ne disent pas la même chose.** `statusCode` est le statut
HTTP ; `code` est le code métier stable envoyé par le serveur (ex. `QUOTA_REACHED`).
Un refus se reconnaît par `code`, jamais par le texte ni par le statut seul : deux
refus de même statut se distinguent par leur code. Vécu (TinWin) : faute de code,
un `contains` sur le texte.

Dans un projet où `code` porte encore le statut HTTP, relire **chaque** lecture de
`code` en migrant : une comparaison sur une valeur non typée (`dynamic`, `Object?`)
continue de compiler et devient toujours fausse.

**Pourquoi `sealed`.** Un `switch` sur un `Failure` scellé est vérifié par le
compilateur : un cas oublié ne compile pas. C'est ce qui permet au state layer de
**réagir par type** ([08](08-etat-agnostique.md)). Un `Either<String, T>` l'empêche :
le `fold` ne reçoit qu'un texte, et plus aucun code ne peut distinguer une panne
réseau d'une session expirée.

**Mapping erreur → `Failure`** (fait dans le Repository / `readOnlineFirst`) :

```dart
Failure toFailure(Object e, [StackTrace? st]) {
  // Défaut du code : il plante, il ne devient pas un message (voir plus bas).
  if (e is Error) Error.throwWithStackTrace(e, st ?? StackTrace.current);
  if (isNetworkError(e)) return const NetworkFailure();
  if (e is ApiHttpException) {
    if (e.statusCode == 401) {
      return e.withCurrentToken
          ? AuthFailure(e.message)                  // session expirée
          : ClientFailure(e.message, statusCode: 401, code: e.errorCode); // identifiants, ou session déjà fermée
    }
    if (e.isServerError) {
      return ServerFailure(e.message, statusCode: e.statusCode, code: e.errorCode);
    }
    if (e.statusCode == 403) return ForbiddenFailure(e.message, e.errorCode);
    if (e.isClientError) {
      return ClientFailure(e.message, statusCode: e.statusCode, code: e.errorCode);
    }
  }
  return UnknownFailure(e.toString());
}
```

Le Repository passe par `toFailureAndReport`, qui appelle cette table et remonte
l'erreur ([10](10-observabilite.md) §10.1).

**Une erreur de programmation n'est pas un `Failure`.** En Dart, `Exception`
signale une situation prévisible (réseau, serveur, saisie) ; `Error` signale un
défaut du code (`StateError`, `TypeError`, `ArgumentError`, appel sans
configuration, état impossible). `toFailure` relance une `Error` avec sa **pile
d'origine** (`Error.throwWithStackTrace`) : elle plante en développement et
remonte au rapport d'erreur, au lieu d'afficher « erreur inconnue » et de
disparaître. D'où les `catch (e, st)` qui transmettent la pile à `toFailure`.

Une forme de réponse inattendue n'est pas un défaut du code : le provider l'a
déjà convertie en réponse inexploitable (§2.2.1) avant ce point.

**Une annulation n'est pas un échec.** L'utilisateur qui ferme un sélecteur natif
(photo, fichier, partage, paiement) n'a rien raté. « Annulé » est une issue normale,
rangée **à droite** de l'`Either`, dans un type scellé propre à l'action, jamais dans
un `Failure` : sinon elle est comptée, remontée et affichée comme une erreur.

```dart
sealed class PickResult { const PickResult(); }
final class Picked    extends PickResult { const Picked(this.path); final String path; }
final class Cancelled extends PickResult { const Cancelled(); }

Future<Either<Failure, PickResult>> pickPhoto();
```

**Un refus qui dépend d'un champ se décide dans le provider.** `toFailure` ne juge
que le statut et le code métier. Quand un même nom de champ veut dire autre chose
d'un endpoint à l'autre, la méthode du provider de cet endpoint prend la décision.

Le renouvellement du jeton, quand il existe, est tenu par un gestionnaire unique
([11](11-session-et-jeton.md)).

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

**Étendre la taxonomie sans casser les appelants.**

- Un échec à traduire en texte passe par un `switch` qui liste tous les cas,
  **sans joker** : un nouveau type ne compile pas tant qu'il n'a pas son texte.
- Avant d'ajouter un sous-type, chercher à la main les `_` et les `is XxxFailure`
  qui le recevraient : l'analyse ne les signale pas.
- Si la couche d'état réagit pareil, préférer un champ typé `reason` (énumération)
  sur un échec existant à un type de plus.

**Un SDK tiers a sa propre table d'erreurs.** Quand un SDK remplace le client
HTTP, ses erreurs ne sont pas forcément des `Exception` et ses pannes réseau sont
des codes numériques. Le provider lève l'erreur du SDK ; un convertisseur dédié,
vérifié contre les constantes du SDK, en fait un `Failure` dans le Repository, et
`isNetworkError` reçoit ces codes. Pour ce SDK, c'est la seule autre table permise.

## 2.5 Les 3 couches de détection réseau

1. **Check interface** (`connectivity_plus`) — rapide, mais peut mentir.
2. **Tenter l'appel + timeout** (`ApiHttp`) — le signal fiable.
3. **Sonde serveur** (ping court) — uniquement à la reconnexion (voir [07](07-connectivite.md)).
