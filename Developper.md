# Développer avec la Suite

Pour les chantiers qui touchent Docs, Meet ou le Keycloak commun. Tout tourne
chez nous, sur la VM de la Suite, derrière une connexion obligatoire.

| Service | Adresse | À quoi il sert |
|---|---|---|
| Keycloak commun | https://auth.gmarquis-hub-suite.duckdns.org | un seul compte pour le Hub, Docs et Meet (realm `lasuite`) |
| Docs | https://docs.gmarquis-hub-suite.duckdns.org | éditeur collaboratif, API externe |
| Meet | https://meet.gmarquis-hub-suite.duckdns.org | visio, API externe pour créer des salles |
| LiveKit | `livekit.gmarquis-hub-suite.duckdns.org` | l'audio et la vidéo de Meet, rien à faire |

Les trois Hub (hackathon, staging, prod) s'identifient par ce Keycloak. La
console d'administration de Keycloak n'est joignable que depuis le LAN (voir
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
| jeton Docs `hub-local` (serveur à serveur) | enregistrer les transcriptions de réunion dans Docs |
| clé LiveKit `hub-local` et son secret | lancer le scribe des réunions en local |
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
OIDC_OP_AUTHORIZATION_ENDPOINT=https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite/protocol/openid-connect/auth
OIDC_OP_TOKEN_ENDPOINT=https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite/protocol/openid-connect/token
OIDC_OP_JWKS_ENDPOINT=https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite/protocol/openid-connect/certs
OIDC_OP_USER_ENDPOINT=https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite/protocol/openid-connect/userinfo
OIDC_OP_INTROSPECTION_ENDPOINT=https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite/protocol/openid-connect/token/introspect
OIDC_OP_LOGOUT_ENDPOINT=https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite/protocol/openid-connect/logout
OIDC_RP_CLIENT_ID=hub-local
OIDC_RP_CLIENT_SECRET=<secret du client hub-local>
OIDC_REDIRECT_ALLOWED_HOSTS="localhost:9800,auth.gmarquis-hub-suite.duckdns.org"
OIDC_STORE_ACCESS_TOKEN=True
# Salles Meet créées par le back du Hub (bouton caméra d'une conversation)
MEET_API_URL=https://meet.gmarquis-hub-suite.duckdns.org/external-api/v1.0
MEET_APPLICATION_CLIENT_ID=<identifiant de l'application Meet hub-local>
MEET_APPLICATION_CLIENT_SECRET=<secret de l'application Meet hub-local>
# Transcriptions des réunions (facultatif)
MEETING_SCRIBE_TOKEN=<un jeton au choix, le même que dans scribe.local>
DOCS_BASE_URL=https://docs.gmarquis-hub-suite.duckdns.org
DOCS_SERVER_TO_SERVER_API_TOKEN=<jeton Docs hub-local>
```

Puis relancer : `make run-matrix`, puis `make run`. Se connecter sur
http://localhost:9800 avec son compte d'équipe.

**Le tableau blanc des réunions** part avec `make run` : `excalidraw` sur
http://localhost:9814 et son serveur de collaboration sur 9815, réglés par
`MEETING_BOARD_BASE_URL` et `MEETING_BOARD_SCENES_URL` (déjà dans
`env.d/development/common`). Après un changement de `docker/excalidraw` :
`docker compose up -d --build excalidraw`.

**Le scribe des réunions** (facultatif : sans lui, pas de transcription, de
clôture automatique ni de participants dans les archives), dans
`env.d/development/scribe.local` (ignoré par git) :

```env
LIVEKIT_URL=wss://livekit.gmarquis-hub-suite.duckdns.org
LIVEKIT_API_KEY=hub-local
LIVEKIT_API_SECRET=<secret de la clé LiveKit hub-local>
MEETING_SCRIBE_TOKEN=<le même jeton que dans common.local>
```

```bash
docker compose --profile transcript up -d --build --no-deps meeting-scribe
docker compose --profile transcript logs -f meeting-scribe
```

`--no-deps` n'est pas facultatif sous Windows : sans lui, compose recrée MinIO et
le casse. Après un changement de `common.local`, relancer Django :
`docker compose restart app-dev`. Les traductions du back ne sont pas dans le
dépôt : `make back-i18n-compile` pour avoir les noms de fichiers et les textes en
français.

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
  `https://auth.gmarquis-hub-suite.duckdns.org/realms/lasuite`, mettre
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

**Dans le Hub, c'est déjà fait** (dans `main` depuis v0.3.0) : le front appelle
`POST /api/v1.0/meetings/` avec les détails de la réunion (voir plus bas), le back
crée la salle avec les réglages `MEET_*` ci-dessus et renvoie `{url, slug}` ; le
front range l'`url` dans l'état du salon Matrix (`io.lasuite.hub.meeting`). Sans
ces réglages, la route répond 503. Ne pas fabriquer d'adresse Meet côté front :
notre Meet refuse les salles qu'il n'a pas créées, et n'accepte que des noms
`abc-defg-hij`.

Ce que fait le back, en deux appels. Jamais depuis le navigateur : le secret de
l'application ne doit pas en sortir.

**1. Un jeton au nom d'un utilisateur**, désigné par son mail :

```http
POST https://meet.gmarquis-hub-suite.duckdns.org/external-api/v1.0/application/token/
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
POST https://meet.gmarquis-hub-suite.duckdns.org/external-api/v1.0/rooms/
Authorization: Bearer <access_token>
Content-Type: application/json

{}
```

Réponse `201` : `url` (le lien à mettre dans le salon), `slug`, `access_level`.
L'application peut aussi lister et relire les salles (`GET .../rooms/`), pas les
modifier ni les supprimer.

## Les réunions dans le code

Deux endroits gardent une réunion :

- **l'état du salon Matrix** (`io.lasuite.hub.meeting`, une clé d'état par salle
  Meet) : ce que voient les membres, écrit par le client de l'organisateur ou par
  Ariane (titre, début, durée prévue, documents, `endedAt`, `endedBy`) ;
- **le back du Hub** (`core.models.Meeting` et ses tables) : ce dont le serveur a
  besoin (salle LiveKit, fin prévue, ordre du jour, fichiers joints, fuseau du
  navigateur, participants, sous-titres, chat de l'appel).

| Route | Qui | Rôle |
|---|---|---|
| `POST /api/v1.0/meetings/` | utilisateur | crée la salle Meet et garde la réunion |
| `PATCH /api/v1.0/meetings/<slug>/` | organisateur | titre, `extend_minutes` |
| `POST /api/v1.0/meetings/<slug>/transcript/` | organisateur | ferme la réunion, crée le Doc de transcription (204 si rien n'a été dit) |
| `POST /api/v1.0/meetings/<slug>/archive/` | organisateur, ou membre avec `openid_token` | ZIP de la réunion fermée (avec le tableau blanc et les documents) |
| `POST /api/v1.0/meetings/<slug>/documents/` | organisateur, ou membre avec `openid_token` | ordre du jour et documents gardés par le Hub |
| `POST /api/v1.0/meetings/<slug>/attachments/` | idem, en multipart | ajoute un fichier à une réunion non clôturée |
| `POST /api/v1.0/meetings/<slug>/attachments/<id>/` | idem | télécharge un de ces fichiers |
| `/api/v1.0/scribe/rooms/…` (`rooms`, `presence`, `segments`, `chat`, `replies`) | scribe, jeton `MEETING_SCRIBE_TOKEN` | suivi des appels |

Trois autres morceaux :

- `core/meeting_notifications.py` — les messages privés d'Ariane (programmée,
  démarrée, clôturée), un salon privé par membre, chaque message envoyé une
  seule fois. Coupés dans les tests (`MEETING_NOTIFICATIONS_ENABLED`).
- `core/boards.py` — la salle et la clé du tableau blanc, dérivées du `slug`
  exactement comme `meetingBoard.ts` côté front, et la lecture de la scène
  chiffrée pour l'archive.
- `features/drivers/implementations/matrixRoomFiles.ts` et
  `matrixAttachments.ts` — les documents d'un salon : messages `m.file`,
  chiffrement des pièces jointes (v2, AES-CTR) dans un salon chiffré.

Le scribe (`src/scribe`) est un service à part : le SDK temps réel de LiveKit
n'existe pas pour Alpine, l'image du back. Ses tests :

```bash
docker build --target test -t hub-scribe-test src/scribe && docker run --rm hub-scribe-test
```

Ils ne tournent pas encore dans la CI.

**Ce qui ne marche pas en local avec le Matrix du staging** : le back local parle
à `http://synapse:8008` (le Matrix local), pas à celui du staging. Donc :
seul l'organisateur télécharge l'archive, et la clôture automatique ne s'inscrit
pas dans le salon (le Doc de transcription est créé quand même). Tester ces deux
points sur le staging.

## Appeler Docs

**Au nom d'un utilisateur, depuis le serveur** (transcriptions) : le back envoie le
jeton serveur à serveur de son environnement, et Docs crée le document pour
l'utilisateur désigné par `sub` et `email` (le même Keycloak).

```http
POST https://docs.gmarquis-hub-suite.duckdns.org/api/v1.0/documents/create-for-owner/
Authorization: Bearer <jeton Docs du Hub>
Content-Type: application/json

{"title": "…", "content": "<markdown>", "sub": "…", "email": "…",
 "send_notification_email": false}
```

Réponse `201` : `{"id": …}` ; le document s'ouvre sur `/docs/<id>/`. Un corps
incomplet répond `400` : c'est aussi la façon de vérifier qu'un jeton est accepté
(`401` sinon).

**Avec le jeton de l'utilisateur connecté.** Docs accepte les **jetons Keycloak des Hub** (`hub-staging`, `hub-prod`,
`hub-local`) : leur audience contient déjà `docs`. Le back du Hub envoie le jeton
de l'utilisateur connecté, Docs le vérifie auprès de Keycloak.

```http
GET https://docs.gmarquis-hub-suite.duckdns.org/external_api/v1.0/documents/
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

- **People** (l'annuaire) a été retiré le 19 septembre. Pendant le hackathon,
  son API serveur (`/resource-server/v1.0/`) n'exposait que les équipes et le
  profil de l'utilisateur, **pas les contacts** : le chantier 6 devra passer par
  sa base ou par une évolution de People.
- **Une application Meet par Hub** : Meet refuse (403) un Hub qui parle au nom
  d'une adresse dont le domaine n'est pas déclaré dans son application. Les
  comptes ayant changé de domaine avec la Suite, les deux domaines sont
  déclarés. `~/suite/meet-applications.py` rejoue tout ça sans casser les
  secrets existants.
- **Meet** a des sous-titres en direct (bouton CC, moteur Kyutai sur notre GPU),
  mais pas d'enregistrement ni de résumé par son propre service : les
  transcriptions du Hub passent par le scribe.
- Aucun mail ne part : invitations et notifications par mail échouent.
- **Le tableau blanc** garde ses dessins chez Excalidraw (chiffrés) le temps de
  la collaboration : héberger ce magasin de scènes reste à faire.

## Pièges rencontrés

- **Ariane ne parle pas depuis un Hub local** : son service d'application
  n'est pas configuré (`bots.local` absent) et son compte pointe sur
  `localhost`, alors que le front local est branché sur le Matrix du staging.
  Les messages d'Ariane que l'on voit alors viennent du **back du staging** :
  tester ses messages sur le staging, après la PR.

- **Django ne répond plus après une erreur d'import** : le rechargement
  automatique reste bloqué sur l'ancienne erreur. `docker compose restart app-dev`.
- **`make lint-pylint` ne voit que les fichiers suivis par git** (comparaison avec
  `origin/main`) : un nouveau fichier jamais ajouté passe en local et échoue en CI.
  Faire `git add` avant, ou lancer `pylint` sur les fichiers voulus.
- **La CI compte la longueur des lignes du CHANGELOG en octets** : un emoji en
  pèse 3 ou 4, la ligne doit rester sous 80 octets.
- **codespell refuse des mots français** (« raison », etc.) dans le code et les
  tests : reformuler, ou demander l'ajout du mot à la liste de la CI.
- **Excalidraw coupe la collaboration dans un cadre** et affiche « I'm not a
  pretzel! » quand la page qui l'ouvre a la même adresse que lui : l'image
  `docker/excalidraw` corrige les deux et remplace son service worker, sinon le
  navigateur garde l'ancienne version en cache.
- **jsdom n'a pas `File.text()`** : lire les fichiers avec `FileReader` dans le
  front, sinon les tests échouent.
- **Un test qui lit `Date.now()` au moment où le code lit l'événement** peut
  tomber une milliseconde plus tard que le « maintenant » du code : figer les
  dates avant l'appel.
- **« Update branch » sur GitHub** peut résoudre un conflit du CHANGELOG en
  supprimant les entrées de la branche : vérifier le CHANGELOG après coup.
