# 11. Session et renouvellement du jeton

Un **seul gestionnaire de session** détient les jetons. Aucun provider, aucun écran
ne les renouvelle ni ne les écrit.

## 11.1 Quatre règles

1. **Un seul renouvellement en vol, partagé par tous les appels.** Un jeton de
   renouvellement qui change à chaque usage fait perdre la session à deux
   renouvellements parallèles.
2. **Un numéro de génération** contre les réponses tardives : une réponse arrivée
   après une déconnexion ou un changement de compte ne réécrit rien.
3. **Les accès au stockage sécurisé passent en file** : une écriture lente ne
   repasse pas après un effacement.
4. **Jamais d'en-tête `Authorization`** sur la connexion, le renouvellement et la
   déconnexion : un serveur qui lit le jeton avant la route refuse l'appel à cause
   d'un jeton périmé.

## 11.2 Le gestionnaire

```dart
class SessionManager {
  SessionManager(this.api, this.store, this.cleanup);
  final AuthApiProvider api;
  final SessionLocalProvider store; // stockage sécurisé
  final SessionCleanup cleanup;     // 09 §9.9

  Session? _session;
  int _generation = 0;
  Future<void>? _refreshing;
  Future<void> _storage = Future.value();

  String? get currentToken => _session?.accessToken;

  Future<void> open(Session session) {
    _generation++;
    _refreshing = null;
    _session = session;
    return _queued(() => store.save(session));
  }

  Future<void> end() async {
    _generation++;
    _refreshing = null;
    _session = null;
    await _queued(store.clear);
    await cleanup.eraseAll();
  }

  /// Envoie avec le jeton courant ; sur 401, renouvelle puis rejoue une fois.
  Future<http.Response> authorized(
      Future<http.Response> Function(String? token) send) async {
    final generation = _generation;
    final used = currentToken;
    final response = await send(used);
    if (response.statusCode != 401 || used == null) return response;
    if (generation != _generation) return response; // autre compte : ne pas rejouer
    if (used == currentToken) await refresh();
    if (generation != _generation || currentToken == used) return response;
    return send(currentToken);
  }

  Future<void> refresh() {
    final running = _refreshing;
    if (running != null) return running;
    late final Future<void> mine;
    mine = _refresh().whenComplete(() {
      if (identical(_refreshing, mine)) _refreshing = null;
    });
    return _refreshing = mine;
  }

  Future<void> _refresh() async {
    final generation = _generation;
    final session = _session;
    if (session == null) return;
    try {
      final next = await api.refresh(session.refreshToken);
      if (generation != _generation) return; // session fermée entre-temps
      _session = next;
      await _queued(() => store.save(next));
    } on ApiHttpException catch (e) {
      if (generation != _generation) return;
      final refused =
          !e.unusable && (e.statusCode == 401 || e.statusCode == 403);
      if (!refused) rethrow;
      await end();
    }
  }

  Future<void> _queued(Future<void> Function() operation) {
    final next = _storage.then((_) => operation());
    _storage = next.catchError((Object _) {});
    return next;
  }
}
```

Rejouer après un 401 est sûr, même pour une écriture : le serveur a refusé la
requête avant de la traiter.

## 11.3 Ce qui ferme la session, et ce qui ne la ferme pas

| Issue du renouvellement | Effet |
|---|---|
| Refusé (401 ou 403 lisible) | fin de session, par le même point d'effacement ([09](09-cache-hive.md) §9.9) |
| Panne réseau, délai dépassé | la session reste ; l'appel rend `NetworkFailure` |
| 5xx, 429, réponse inexploitable | la session reste ; l'appel rend l'échec correspondant |

**Limite connue.** Avec un jeton de renouvellement à usage unique et sans délai de
grâce côté serveur, une réponse perdue fait perdre la session au renouvellement
suivant. Cela se règle côté serveur, pas dans l'app.

Un 401 qui subsiste suit la règle du jeton courant ([02](02-reseau-et-erreurs.md) §2.4).

## 11.4 Vérifications

- Deux appels en 401 en même temps → **un seul** renouvellement.
- Déconnexion pendant un renouvellement → aucune session réécrite.
- Renouvellement refusé → tout est effacé ; panne réseau → rien ne l'est.
- Aucun `Authorization` sur les routes de connexion, renouvellement, déconnexion.
