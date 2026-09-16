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
| Mon compte | https://compte.hack42-suite.duckdns.org | fournisseur d'identité de La Suite, base du chantier 10 |

Le Hub staging, le Hub prod et People s'identifient déjà par ce Keycloak. Les
consoles d'administration sont ouvertes pendant le hackathon (voir
[[Deploiement]]) ; les accès se demandent à Greg.

## Les comptes

- Chacun a **son compte personnel** : le même login et le même mot de passe
  qu'avant sur le Hub.
- Adresse mail : `login@hack42-suite.duckdns.org`.
- Pas d'inscription libre. Un compte en plus, un compte bloqué : demander à Greg.

## Les secrets

Pour brancher un Hub lancé en local sur la Suite :

| Secret ou fichier | Pour |
|---|---|
| client `hub-local` | la connexion de Django au Keycloak commun |
| application Meet `hub-local` (identifiant et secret) | créer des salles Meet |
| client `matrix-auth-local` | seulement pour garder un Matrix local sur le Keycloak commun |
| script `hack42-matrix-staging.sh` | brancher le chat sur le Matrix du staging et ses bots |

Ils se demandent **à Greg, en privé**, qui fournit aussi une doc d'installation
complète. Ils ne vont **jamais** dans le dépôt, dans ce wiki, dans un salon ou
dans une issue. Si l'un d'eux fuit, Greg le change et tout le monde récupère le
nouveau.

Staging et prod ont leurs propres secrets, posés sur leurs VM : on n'y touche pas.

## Brancher son Hub local

Testé sous Windows 11 le 15/09 (Git Bash, `ezwinports.make`, Docker Desktop).
Dans son clone du fork, **sans jamais commiter ces changements**.

⚠️ Toujours démarrer par `make` (`make run-matrix`, `make run`), jamais par un
`docker compose up` à la main : le Makefile choisit l'utilisateur des conteneurs
selon le système, et sous Windows un `docker compose up` casse MinIO et le front.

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
OIDC_STORE_ACCESS_TOKEN=True
# Salles Meet créées par le back du Hub (bouton caméra d'une conversation)
MEET_API_URL=https://meet.hack42-suite.duckdns.org/external-api/v1.0
MEET_APPLICATION_CLIENT_ID=<identifiant de l'application Meet hub-local>
MEET_APPLICATION_CLIENT_SECRET=<secret de l'application Meet hub-local>
```

Puis relancer : `make run-matrix`, puis `make run`. Se connecter sur
http://localhost:9800 avec son compte d'équipe.

**Le chat**, au choix :

- **Matrix du staging, avec ses salons et ses 100 bots** (conseillé) : lancer
  `bash ../hack42-matrix-staging.sh` depuis le clone (`annuler` pour revenir,
  `etat` pour vérifier). Il remplace l'adresse du Matrix, codée en dur dans
  `src/frontend/apps/hub/src/features/matrix/config.ts`, et cache ce fichier à
  git (`skip-worktree`) : il ne part pas dans un commit. La connexion passe par le
  MAS du staging et le Keycloak commun, avec le même compte ; les bots vous
  ajoutent aux salons dans la minute. C'est le staging **partagé** : ce que vous
  envoyez, l'équipe le voit. Testé de bout en bout le 15/09.
- **Matrix local, vide** : dans `docker/matrix/mas/config.yaml`, bloc
  `upstream_oauth2`, remplacer `http://localhost:9803/realms/hub` et
  `http://nginx:9803/realms/hub` par
  `https://auth.hack42-suite.duckdns.org/realms/lasuite`, mettre
  `client_id: matrix-auth-local` et son `client_secret`, puis
  `docker compose -f compose.yml -f compose.matrix.yml restart mas` (MAS ne lit
  sa config qu'au démarrage). Ce fichier est suivi par git :
  `git checkout -- docker/matrix/mas/config.yaml` avant tout commit.

**Erreur `ImmatureSignatureError … token is not yet valid (iat)` au retour de
Keycloak** : l'horloge du PC retarde sur celle du serveur, même d'une fraction
de seconde (Docker suit l'horloge du système ; constaté le 15/09 avec 0,3 s de
retard sous Windows). Keycloak date le jeton à la seconde et aucune tolérance
n'est réglable dans les bibliothèques OIDC : la connexion échoue alors une fois
sur plusieurs. Retenter suffit souvent ; pour de bon, resynchroniser l'heure du
PC puis se reconnecter :

| Système | Commande |
|---|---|
| Windows (PowerShell administrateur) | `w32tm /resync /force` |
| Linux | `sudo chronyc makestep` ou `sudo timedatectl set-ntp true` |
| macOS | `sudo sntp -sS time.apple.com` |

Comment le PC parle au serveur : tout part du PC en HTTPS vers les adresses
publiques (pas de VPN, rien à ouvrir chez soi). Quand Keycloak ou MAS renvoie vers
`http://localhost:9800`, c'est le navigateur qui suit le lien ; le serveur n'a
qu'autorisé cette adresse de retour.

## Créer une salle Meet (testé le 15/09, depuis un PC de dev)

**Dans le Hub, c'est déjà fait** (branche `feat/temporary-meeting-channel`) : le
front appelle `POST /api/v1.0/meetings/`, le back crée la salle avec les
réglages `MEET_*` ci-dessus et renvoie `{url, slug}` ; le front range l'`url`
dans l'état du salon Matrix (`io.lasuite.hub.meeting`). Sans ces réglages, la
route répond 503. Ne pas fabriquer d'adresse Meet côté front : notre Meet refuse
les salles qu'il n'a pas créées, et n'accepte que des noms `abc-defg-hij`.

Ce que fait le back, en deux appels. Jamais depuis le navigateur : le secret de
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
`OIDC_STORE_ACCESS_TOKEN` dans le Hub (le jeton est dans
`request.session["oidc_access_token"]`).

**Testé le 16/09 depuis un Hub local** (client `hub-local`, jeton d'un vrai
utilisateur) : lister (200), créer (201), relire (200).

⚠️ **Le jeton ne vit que 5 minutes** et le Hub ne le renouvelle pas : passé ce
délai, Docs répond `400` (« Introspected user is not active »), pas `401`. Pour
un appel durable, activer aussi `OIDC_STORE_REFRESH_TOKEN` et renouveler le jeton
avant l'appel, ou demander à Greg d'allonger la durée des jetons du realm.

## Ce qui n'est pas là

- **People** est branché sur le Keycloak commun, mais son API serveur
  (`/resource-server/v1.0/`) n'expose que les équipes et le profil de
  l'utilisateur, **pas les contacts** : le poste et le service d'une fiche ne
  sont lisibles que connecté à People (`/api/v1.0/contacts/`). Le chantier 6
  devra passer par sa base ou par une évolution de People.
- **Meet** tourne sans enregistrement, transcription ni résumé.
- Aucun mail ne part : invitations et notifications par mail échouent.
