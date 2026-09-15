# Développer avec la Suite

Pour les chantiers qui touchent Docs, Meet ou le Keycloak commun. Tout tourne
chez nous, sur la VM 132, derrière une connexion obligatoire.

| Service | Adresse | À quoi il sert |
|---|---|---|
| Keycloak commun | https://auth.hack42-suite.duckdns.org | un seul compte pour le Hub, Docs et Meet (realm `lasuite`) |
| Docs | https://docs.hack42-suite.duckdns.org | éditeur collaboratif, API externe |
| Meet | https://meet.hack42-suite.duckdns.org | visio, API externe pour créer des salles |
| LiveKit | `livekit.hack42-suite.duckdns.org` | l'audio et la vidéo de Meet, rien à faire |
| People | https://people.hack42-suite.duckdns.org | l'annuaire : 1036 fiches, une organisation (DINUM) |

Le Hub staging, le Hub prod et People s'identifient déjà par ce Keycloak.

## Les comptes

- Chacun a **son compte personnel** : le même login et le même mot de passe
  qu'avant sur le Hub.
- Adresse mail : `login@hack42-suite.duckdns.org`.
- Pas d'inscription libre. Un compte en plus, un compte bloqué : demander à Greg.

## Les secrets

Pour brancher un Hub lancé en local sur la Suite, il faut trois secrets :

| Secret | Pour |
|---|---|
| client `hub-local` | la connexion de Django au Keycloak commun |
| client `matrix-auth-local` | la connexion de MAS au Keycloak commun |
| application Meet `hub-local` (identifiant et secret) | créer des salles Meet |

Ils se demandent **à Greg, en privé**. Ils ne vont **jamais** dans le dépôt, dans
ce wiki, dans un salon ou dans une issue. Si l'un d'eux fuit, Greg le change et
tout le monde récupère le nouveau.

Staging et prod ont leurs propres secrets, posés sur leurs VM : on n'y touche pas.

## Brancher son Hub local

Dans son clone du fork, **sans jamais commiter ces changements**.

**Django**, dans `env.d/development/common.local` (ignoré par git) :

```env
OIDC_OP_AUTHORIZATION_ENDPOINT=https://auth.hack42-suite.duckdns.org/realms/lasuite/protocol/openid-connect/auth
OIDC_OP_TOKEN_ENDPOINT=https://auth.hack42-suite.duckdns.org/realms/lasuite/protocol/openid-connect/token
OIDC_OP_JWKS_ENDPOINT=https://auth.hack42-suite.duckdns.org/realms/lasuite/protocol/openid-connect/certs
OIDC_OP_USER_ENDPOINT=https://auth.hack42-suite.duckdns.org/realms/lasuite/protocol/openid-connect/userinfo
OIDC_OP_INTROSPECTION_ENDPOINT=https://auth.hack42-suite.duckdns.org/realms/lasuite/protocol/openid-connect/token/introspect
OIDC_OP_LOGOUT_ENDPOINT=https://auth.hack42-suite.duckdns.org/realms/lasuite/protocol/openid-connect/logout
OIDC_RP_CLIENT_ID=hub-local
OIDC_RP_CLIENT_SECRET=<secret du client hub-local>
OIDC_REDIRECT_ALLOWED_HOSTS="localhost:9800,auth.hack42-suite.duckdns.org"
```

**MAS**, dans `docker/matrix/mas/config.yaml`, bloc `upstream_oauth2` :

- `issuer` et `authorization_endpoint`, `token_endpoint`, `jwks_uri`,
  `userinfo_endpoint` : remplacer `http://localhost:9803/realms/hub` et
  `http://nginx:9803/realms/hub` par
  `https://auth.hack42-suite.duckdns.org/realms/lasuite` ;
- `client_id: matrix-auth-local` et son `client_secret`.

Ce fichier est suivi par git : `git checkout -- docker/matrix/mas/config.yaml`
avant de commiter quoi que ce soit.

Puis relancer : `make run-matrix`, et `docker compose up -d --force-recreate app-dev`.
Le compte Matrix local est créé à la première connexion.

## Créer une salle Meet (testé le 15/09)

Deux appels, depuis le back du Hub. Jamais depuis le navigateur : le secret de
l'application ne doit pas en sortir.

**1. Un jeton au nom d'un utilisateur**, désigné par son mail :

```http
POST https://meet.hack42-suite.duckdns.org/external-api/v1.0/application/token/
Content-Type: application/json

{"client_id": "<identifiant>", "client_secret": "<secret>",
 "grant_type": "client_credentials", "scope": "gmarquis@hack42-suite.duckdns.org"}
```

Réponse : `access_token`, valable une heure. Seules les adresses
`@hack42-suite.duckdns.org` sont acceptées (403 sinon). Si la personne ne s'est
jamais connectée à Meet, Meet lui crée un compte provisoire, rattaché à sa
première connexion.

**2. La salle :**

```http
POST https://meet.hack42-suite.duckdns.org/external-api/v1.0/rooms/
Authorization: Bearer <access_token>
Content-Type: application/json

{}
```

Réponse `201` : `url` (le lien à mettre dans le salon), `slug`, `access_level`.
L'application peut aussi lister et relire les salles (`GET .../rooms/`), pas les
modifier ni les supprimer.

## Appeler Docs

Docs accepte les **jetons Keycloak des Hub** (`hub-staging`, `hub-prod`,
`hub-local`) : leur audience contient déjà `docs`. Le back du Hub envoie le jeton
de l'utilisateur connecté, Docs le vérifie auprès de Keycloak.

```http
GET https://docs.hack42-suite.duckdns.org/external_api/v1.0/documents/
Authorization: Bearer <jeton Keycloak de l'utilisateur>
```

Ouvert : lister, lire, créer des documents et leurs enfants ; gérer les accès
(`/documents/{id}/accesses/`) et les invitations (`/documents/{id}/invitations/`).
Sans jeton, Docs répond 401.

Pour que Django garde le jeton de l'utilisateur, il faut activer
`OIDC_STORE_ACCESS_TOKEN` dans le Hub. **Pas encore testé avec un vrai jeton
d'utilisateur** : le premier qui le fait note le résultat ici.

## Ce qui n'est pas là

- **People** est branché sur le Keycloak commun, mais son API serveur
  (`/resource-server/v1.0/`) n'expose que les équipes et le profil de
  l'utilisateur, **pas les contacts** : le poste et le service d'une fiche ne
  sont lisibles que connecté à People (`/api/v1.0/contacts/`). Le chantier 6
  devra passer par sa base ou par une évolution de People.
- **Meet** tourne sans enregistrement, transcription ni résumé.
- Aucun mail ne part : invitations et notifications par mail échouent.
