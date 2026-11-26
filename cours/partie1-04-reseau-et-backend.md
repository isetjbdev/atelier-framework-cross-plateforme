# Chapitre 4 : Réseau et backend

> *Dernière mise à jour : novembre 2026.*

Presque toutes les applications mobiles dialoguent avec un serveur : authentification, données métier, notifications, paiements. Or le réseau mobile est lent, intermittent et hostile. Ce chapitre présente les mécanismes de communication, d'authentification et de temps réel, ainsi que les pratiques qui rendent ces échanges robustes.

## 1. Architecture client-serveur

L'application mobile est un **client** : elle n'héberge pas la logique critique ni les données de référence. Le **backend** expose des services via des API. Plusieurs modèles existent :

- **Backend sur mesure** : API développée en interne (Node.js, .NET, Java, Python…). Contrôle total, effort de développement et d'exploitation.
- **Backend as a Service (BaaS)** : Firebase, Supabase, Appwrite, AWS Amplify. Authentification, base de données et stockage prêts à l'emploi, idéal pour prototyper.
- **API tierces** : services de paiement, cartographie, météo, etc.
- **BFF (*Backend For Frontend*)** : une couche d'API dédiée à l'application mobile, qui agrège plusieurs services et adapte les réponses (moins de données, moins d'appels).

> **Principe de sécurité majeur :** ne jamais faire confiance au client. Toute règle d'autorisation, de validation et de calcul sensible doit être appliquée **côté serveur**, car l'application peut être décompilée, modifiée ou contournée.

## 2. Les styles d'API

### 2.1 REST

Style dominant : des **ressources** identifiées par des URL, manipulées via les verbes HTTP.

| Verbe | Usage | Exemple |
|---|---|---|
| `GET` | Lire | `GET /commandes/42` |
| `POST` | Créer | `POST /commandes` |
| `PUT` / `PATCH` | Remplacer / modifier partiellement | `PATCH /commandes/42` |
| `DELETE` | Supprimer | `DELETE /commandes/42` |

Points à maîtriser :

- **Codes de statut HTTP** : `200` succès, `201` créé, `204` sans contenu, `400` requête invalide, `401` non authentifié, `403` interdit, `404` introuvable, `409` conflit, `429` trop de requêtes, `500` erreur serveur.
- **En-têtes** : `Authorization`, `Content-Type`, `Accept-Language`, `If-None-Match` (mise en cache conditionnelle via ETag).
- **Pagination** : par page/offset (simple, instable si les données changent) ou par **curseur** (plus fiable pour les flux).
- **Filtrage, tri, sélection de champs** pour limiter les volumes.
- **Versionnement** (`/v2/...`) : indispensable car les anciennes versions de l'application restent en circulation longtemps, et il est impossible de forcer tout le monde à mettre à jour immédiatement.

### 2.2 GraphQL

Le client décrit exactement les données dont il a besoin dans une seule requête.

- **Avantages** : pas de sur-récupération ni de sous-récupération, moins d'allers-retours, schéma fortement typé, excellent pour les écrans agrégeant plusieurs sources.
- **Inconvénients** : complexité côté serveur, mise en cache HTTP moins directe, risque de requêtes coûteuses (nécessite limites de profondeur et de coût).

### 2.3 Autres options

- **gRPC / Protocol Buffers** : binaire, compact et rapide ; intéressant pour des volumes élevés ou la communication entre services.
- **tRPC, OpenAPI avec génération de clients** : pour partager des types entre client et serveur et éviter les incohérences.

### 2.4 Format des données

**JSON** est le standard : lisible, universel. Points d'attention : dates (toujours en ISO 8601, idéalement UTC), nombres décimaux et monnaies (éviter les flottants, privilégier des entiers en centimes), valeurs nulles vs absentes, encodage UTF-8 (indispensable pour les caractères accentués et arabes).

## 3. Fiabilité des appels réseau

### 3.1 Gérer l'imperfection

Un appel réseau peut échouer de multiples façons : absence de connexion, délai dépassé, serveur surchargé, réponse tronquée, changement de réseau (wifi vers 4G) en cours de requête.

Bonnes pratiques :

- **Délais d'expiration (*timeouts*)** explicites : connexion, lecture. Un appel sans timeout peut bloquer indéfiniment.
- **Nouvelles tentatives avec attente exponentielle** (*retry with backoff*) pour les erreurs transitoires, avec ajout d'aléa (*jitter*) pour éviter que tous les clients réessaient en même temps.
- **Idempotence** : pour les créations, envoyer une **clé d'idempotence** afin qu'un renvoi ne crée pas de doublon (ex. : double paiement).
- **Annulation** des requêtes devenues inutiles (l'utilisateur a quitté l'écran).
- **Déduplication** : éviter d'envoyer dix fois la même requête simultanée.
- **Détection de connectivité** : informer l'utilisateur, mais ne jamais s'y fier aveuglément (« connecté » ne signifie pas « Internet fonctionne »).

### 3.2 Gestion des erreurs et expérience utilisateur

Distinguer les catégories d'erreurs et y répondre différemment :

| Type d'erreur | Réponse adaptée |
|---|---|
| Pas de réseau | Message clair, mode hors ligne, bouton « Réessayer » |
| Timeout / serveur indisponible | Réessai automatique puis message |
| `401` | Tentative de rafraîchissement du jeton, sinon retour à la connexion |
| `4xx` de validation | Afficher les erreurs champ par champ |
| `5xx` | Message générique, journalisation, ne pas exposer de détails techniques |

Toujours **journaliser** les erreurs (sans données sensibles) pour pouvoir les analyser en production.

### 3.3 Performance réseau

- **Réduire le volume** : compression (gzip/Brotli), champs limités, images dimensionnées côté serveur, formats modernes (WebP, AVIF).
- **Réduire le nombre d'appels** : regrouper, mettre en cache, précharger intelligemment.
- **HTTP/2 et HTTP/3** : multiplexage, connexions réutilisées.
- **Cache HTTP** : `Cache-Control`, ETag.
- **Éviter les appels en cascade** qui additionnent la latence.
- Tester sous **réseau dégradé** (3G lent, perte de paquets) avec des simulateurs de conditions réseau.

## 4. Authentification et autorisation

### 4.1 Les concepts

- **Authentification** : prouver qui l'on est (identifiant et mot de passe, biométrie, code à usage unique).
- **Autorisation** : définir ce que l'on a le droit de faire (rôles, permissions).

### 4.2 Jetons et sessions

Sur mobile, on utilise généralement des **jetons** plutôt que des cookies de session :

- **Jeton d'accès (*access token*)** : courte durée (minutes), envoyé à chaque requête dans `Authorization: Bearer ...`.
- **Jeton de rafraîchissement (*refresh token*)** : longue durée, utilisé uniquement pour obtenir un nouveau jeton d'accès. À stocker dans le **stockage sécurisé**, avec rotation et révocation côté serveur.
- **JWT (JSON Web Token)** : format courant de jeton signé, contenant des revendications (*claims*) lisibles. Attention : un JWT est **signé, pas chiffré**. Ne jamais y placer d'information confidentielle.

Flux typique de rafraîchissement : une requête reçoit un `401` → le client demande un nouveau jeton avec le *refresh token* → rejoue la requête. Il faut **sérialiser** ces rafraîchissements : si dix requêtes échouent simultanément, un seul rafraîchissement doit avoir lieu.

### 4.3 OAuth 2.0 et OpenID Connect

Standards pour déléguer l'authentification (« Se connecter avec Google / Apple / Microsoft ») ou intégrer une authentification d'entreprise (SSO).

- Sur mobile, utiliser le flux **Authorization Code avec PKCE**, via le navigateur système (pas une WebView intégrée).
- **OpenID Connect** ajoute une couche d'identité (jeton d'identité, informations de profil).
- Sur iOS, une application qui propose une connexion sociale (Google, Facebook…) doit aussi offrir une option de connexion équivalente qui respecte les exigences de confidentialité d'Apple (données limitées au nom et à l'e-mail, possibilité de masquer l'adresse, pas de suivi publicitaire sans consentement). « Se connecter avec Apple » remplit ces conditions, mais n'est plus la seule solution admise.

### 4.4 Autres mécanismes

- **Biométrie** (Face ID, empreinte) : généralement un moyen de **déverrouiller** un secret local, pas un remplacement de l'authentification serveur.
- **Authentification multifacteur (MFA)** : SMS (le moins sûr), application d'authentification, clés de sécurité, *passkeys* (de plus en plus répandues).
- **Gestion de la déconnexion** : révoquer les jetons côté serveur, effacer les données locales.

## 5. Notifications push

### 5.1 Principe

Une notification push permet au serveur d'atteindre l'utilisateur même quand l'application est fermée.

- **APNs** (Apple Push Notification service) pour iOS.
- **FCM** (Firebase Cloud Messaging) pour Android, utilisable aussi pour iOS comme couche d'abstraction.

Flux : l'application demande l'autorisation → obtient un **jeton d'appareil** → l'envoie au backend → le backend envoie la notification au service push → celui-ci la remet à l'appareil.

### 5.2 Points d'attention

- **Autorisation** : iOS exige l'accord explicite de l'utilisateur ; Android l'exige aussi depuis la version 13. Choisir le **bon moment** pour demander (après avoir expliqué la valeur), car un refus est difficile à rattraper.
- **Types** : notifications visibles, **notifications silencieuses** (réveil pour synchroniser, soumis à des limites strictes), notifications riches (images, actions).
- **Jetons d'appareil** : ils changent ; gérer le renouvellement et la suppression à la déconnexion.
- **Canaux** (Android) : permettent à l'utilisateur de régler finement chaque catégorie.
- **Bonnes pratiques** : contenu utile et personnalisé, fréquence maîtrisée, ne pas transmettre de données sensibles dans le texte (visible sur l'écran verrouillé), liens profonds vers l'écran concerné.

## 6. Temps réel

Quand l'information doit arriver sans que le client la demande :

| Technique | Principe | Usage |
|---|---|---|
| **Polling** | Le client interroge périodiquement | Simple, mais gaspille batterie et réseau |
| **Long polling** | Requête maintenue ouverte jusqu'à nouvelle donnée | Compromis historique |
| **WebSockets** | Connexion bidirectionnelle persistante | Chat, tableaux de bord, jeux collaboratifs |
| **Server-Sent Events** | Flux serveur vers client | Flux d'événements simples |
| **Push** | Notification du système | Réveil de l'application fermée |

Points délicats : les connexions persistantes sont **coupées en arrière-plan** par le système, il faut **reconnecter automatiquement** (avec attente progressive), **rattraper les messages manqués** au retour (via un identifiant du dernier événement reçu) et gérer les changements de réseau.

## 7. Résumé du chapitre

| À retenir | |
|---|---|
| Principe | Le serveur fait autorité ; ne jamais faire confiance au client |
| API | REST (standard), GraphQL (flexibilité), gRPC (performance) ; versionner |
| Fiabilité | Timeouts, retries exponentiels, idempotence, annulation |
| Authentification | Jeton d'accès court + refresh token en stockage sécurisé ; OAuth2/OIDC avec PKCE |
| Push | APNs/FCM, demander l'autorisation au bon moment |
| Temps réel | WebSockets avec reconnexion et rattrapage ; push pour l'arrière-plan |

## 8. Pour aller plus loin

- Simuler un réseau dégradé et observer le comportement de votre application.
- Implémenter un flux d'authentification complet avec rafraîchissement de jeton sérialisé.
- Lire la spécification d'OAuth 2.0 pour applications natives (RFC 8252) et PKCE (RFC 7636).

## 9. Dans React Native

La couche de service, TanStack Query et la gestion des erreurs réseau sont traitées dans la **partie 2, étape 4** (`partie2-04-etat-et-donnees.md`). L'implémentation de la connexion (OAuth avec PKCE, rafraîchissement du jeton) se trouve dans l'**étape 3** (`partie2-03-navigation.md`), et les notifications push dans l'**étape 5** (`partie2-05-fonctionnalites-natives.md`).
