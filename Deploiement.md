# Déploiement

Les scripts de déploiement vivent sur les VM, hors du dépôt : ils ne
concernent que notre installation.

## Les deux environnements

| | Adresse | VM | Suit |
|---|---|---|---|
| **prod** | https://hack42-hub.duckdns.org | 130 `hack-prod-01` | le dernier tag `v*` |
| **staging** | https://hack42-staging.duckdns.org | 131 `hack-staging-01` | la branche `main` |

Chaque environnement expose aussi `auth.` (Keycloak), `matrix.` (Synapse),
`mas.` (MAS) et `board.` (le tableau blanc des réunions) devant son domaine.

## Publier

Les branches du hackathon partent directement du `main` du fork et y reviennent
par PR : pas de branche intermédiaire, pas de base `upstream/main`.

```bash
git push origin main                      # staging, dans les 2 minutes
git tag v0.6.0 && git push origin v0.6.0  # prod, dans les 2 minutes
```

Chaque VM interroge le fork toutes les deux minutes et se met à jour seule.
Pas de runner GitHub : le fork est public, et un runner auto-hébergé y
exécuterait le code de n'importe quelle PR sur notre serveur.

Les sources sont montées dans les conteneurs : un changement de code s'applique
sans reconstruire. Une dépendance modifiée (`package.json`, `yarn.lock`,
`pyproject.toml`, `uv.lock`, un `Dockerfile`) reconstruit les images, ce qui
prend quelques minutes.

Dernière mise en production : **v0.6.0** (17 septembre) — panneau de gauche
remanié, réglages des notifications, documents Docs des réunions, saut vers un
message corrigé.

Un tag posé juste après un passage du timer attend le passage suivant : la
prod ne déploie pas plus vite que ses deux minutes.

## Suivre un déploiement

Sur GitHub, la section **Deployments** de la page du dépôt montre le commit
déployé sur chaque environnement, son état et un lien vers le site. Le détail :

```bash
ssh greg@192.168.1.131 journalctl -u hub-deploiement -f   # staging
ssh greg@192.168.1.130 journalctl -u hub-deploiement -f   # prod
```

Un déploiement dont la vérification échoue n'est pas marqué comme fait : le
passage suivant réessaie. Pour forcer un redéploiement du même commit :

```bash
ssh greg@192.168.1.131 'FORCER=1 ~/deploiement/deployer.sh staging hack42-staging.duckdns.org'
```

## Sur chaque VM

| Chemin | Rôle |
|---|---|
| `~/deploiement/deployer.sh` | Récupère le code, configure, démarre ou met à jour, vérifie, prévient GitHub. Lancé par le timer systemd `hub-deploiement`. |
| `~/deploiement/configurer.py` | Remplace `localhost` par les adresses publiques dans `~/hub`. Rejoué à chaque déploiement. |
| `~/deploiement/comptes.sh` | Crée les comptes de l'équipe et de démo dans le Keycloak local du Hub, inutilisé tant que `suite.env` existe. |
| `~/deploiement/suite.env` | Branche le Hub sur le Keycloak commun de la Suite, et active les transcriptions des réunions (voir plus bas). |
| `~/deploiement/matrix-devs-locaux` | Fichier vide, sur la VM 131 seulement : le MAS du staging accepte aussi le retour vers `http://localhost:9800`, pour qu'un front lancé sur un PC de dev se connecte au Matrix du staging et à ses bots. |
| `~/hub/env.d/development/scribe.local` | Réglages du scribe des réunions, écrits par `configurer.py` (600). Sans eux, le scribe n'est pas lancé. |
| `~/deploiement/etat/` | Commit et domaine déployés, marqueurs du premier déploiement. |
| `~/hub` | Clone du fork, remis sur la cible à chaque passage : ne rien y modifier à la main. |

Secrets, hors dépôt, en droits 600 :

- `~/hub-comptes.txt` — logins et mots de passe des comptes, lus par `comptes.sh` ;
- `~/hub-identifiants.txt` — mots de passe générés pour remplacer ceux de la
  stack de dev (Keycloak `hub`, superutilisateur Django) ;
- `~/hub-github-token` — jeton GitHub à grain fin, limité au dépôt et à la
  permission *Deployments*. Sans lui, le déploiement marche mais n'apparaît pas
  sur GitHub. Il expire vers le 14 octobre.

## La Suite : Keycloak commun, Docs, Meet et Mon compte

Sur la VM 132 `hack-suite-01`, dans `~/suite`. Voir aussi [[Developper]].

| Service | Adresse | Port sur la VM |
|---|---|---|
| Keycloak commun (realm `lasuite`) | https://auth.hack42-suite.duckdns.org | 8080 |
| Docs v5.6.1 | https://docs.hack42-suite.duckdns.org | 8081 |
| Meet v1.31.0 | https://meet.hack42-suite.duckdns.org | 8082 |
| LiveKit v1.13.7 | https://livekit.hack42-suite.duckdns.org | 7880, média 7883/tcp et 7884/udp |
| Agent de sous-titres de Meet (`meet-agents`) | aucune : il rejoint les appels | — |
| Mon compte (`suitenumerique/accounts`, images `main`) | https://compte.hack42-suite.duckdns.org | 8084 |

**Les deux Hub s'identifient par ce Keycloak.** Sur chaque VM du Hub,
`~/deploiement/suite.env` (droits 600) porte le domaine de la Suite et les
secrets des clients `hub-<env>` et `matrix-auth-<env>`. `configurer.py` le lit :
Django et MAS pointent alors sur le realm `lasuite`. Tant que ce fichier existe,
`deployer.sh` arrête le Keycloak local du Hub après chaque démarrage et vérifie le
realm `lasuite` à sa place ; `auth.hack42-hub` et `auth.hack42-staging` renvoient
vers `auth.hack42-suite`. Sans ce fichier, le Hub reprend son Keycloak local.

**Accès.** Chaque application demande une connexion. Pas d'inscription libre,
verrou d'un quart d'heure après dix échecs. Pour aller vite pendant le hackathon,
**les consoles d'administration sont ouvertes sur Internet**, derrière leur propre
connexion :

- Keycloak : https://auth.hack42-suite.duckdns.org/admin/lasuite/console/, avec
  son compte d'équipe (les six comptes de l'équipe ont le rôle `realm-admin` du
  realm `lasuite`, pas les comptes de démo) ; le realm `master` garde son compte
  `admin` ;
- `/admin` de Docs, Meet, People et Mon compte : super-utilisateur
  `admin@hack42-suite.duckdns.org` dans chacun ;
- `/admin` des deux Hub : super-utilisateur Django de chaque environnement.

Les mots de passe d'administration ne sont pas ici : demander à Greg. À refermer
à la fin du hackathon.

**Mon compte** est le fournisseur d'identité de La Suite (issuer
`https://compte.hack42-suite.duckdns.org/api/v1.0/o`). Il se place devant un
fournisseur de type ProConnect : ici, le client `accounts` du Keycloak commun,
qui lui fournit les scopes `given_name`, `usual_name` et `siret` et un userinfo
signé (RS256). Connexion : `GET /api/v1.0/login/`. Le Hub, Docs et Meet ne
passent pas encore par lui (chantier 10 de [[Objectifs]]).

```bash
ssh greg@192.168.1.132
cd ~/suite
docker compose ps                       # état
docker compose logs -f meet-backend     # journaux d'un service
./installer.sh                          # tout remettre en place, reprenable
./keycloak-lasuite.sh                   # réappliquer realm, clients et comptes
./meet-applications.sh                  # créer les applications Meet manquantes
```

Secrets, sur la VM 132 uniquement, en droits 600 :

- `~/suite/.env` — mots de passe des bases, secrets de Docs, Meet, LiveKit, et
  secrets de tous les clients Keycloak ; pour chaque Hub (`LOCAL`, `STAGING`,
  `PROD`), la clé LiveKit de son scribe (`LIVEKIT_HUB_<ENV>_SECRET`) et son
  jeton serveur à serveur pour Docs (`DOCS_HUB_<ENV>_TOKEN`) ;
- `~/suite/meet-applications.env` — identifiants et secrets des applications
  Meet `hub-staging`, `hub-prod`, `hub-local` ;
- `~/suite-comptes.txt` — les comptes, même format que `~/hub-comptes.txt` ;
- `~/hack42-admins.txt` — tous les accès d'administration, Hub compris.

`./keycloak-lasuite.sh` ajoute aussi `first_name`, `last_name` et `usual_name` au
scope `profile` : sans eux, le Hub, Docs, People et Meet créent les comptes avec
un nom vide.

**Réseau.** Pare-feu Proxmox de la VM 132 : SSH depuis le LAN, ports
d'application depuis Caddy et les VM du Hub, média LiveKit depuis Internet. La
Bbox redirige 7883/tcp et 7884/udp vers 192.168.1.132.

### People

L'annuaire reste sur la VM 131, dans `~/people`, en mode développement, publié
sur https://people.hack42-suite.duckdns.org : Caddy envoie `/api`, `/static`,
`/o` et `/resource-server` à Django (8071), le reste au front (3000).

`~/deploiement/people-suite.py` le branche sur le Keycloak commun, et se rejoue :

```bash
ssh greg@192.168.1.131 'python3 ~/deploiement/people-suite.py'
```

- Il écrit les variables de connexion dans `env.d/development/common` (droits
  600, sauvegarde `common.avant-suite`) et corrige `settings.py`,
  `.env.development` et `next.config.js` pour l'adresse publique.
- Il rattache les comptes déjà présents dans People à leur identité du Keycloak
  commun, par `~/deploiement/people-comptes.csv` : même utilisateur, même
  organisation. Le secret du client `people` est dans
  `~/deploiement/people-suite.env` (600).
- Un nouveau compte Keycloak entre dans l'organisation de la DINUM grâce au
  claim `siret` fixé sur le client `people`.

Après un redémarrage de la VM 131, People se relance à la main :
`cd ~/people && docker compose up -d --pull never app-dev frontend-dev celery-dev celery-beat-dev nginx maildev dimail`.

## Réunions : sous-titres et transcriptions

Depuis v0.3.0, une réunion lancée depuis le Hub a des sous-titres en direct, une
transcription enregistrée dans Docs, une clôture automatique, une archive
téléchargeable, et Ariane répond dans le chat de l'appel. Quatre pièces :

| Pièce | Où | Rôle |
|---|---|---|
| **Kyutai STT** (`moshi-server`, modèle `stt-1b-en_fr`) | LXC 140, port 8089, service `kyutai-stt` | Transcrit l'audio en direct, en français et en anglais, sur le GPU. |
| **Agent de sous-titres** (`meet-agents`) | VM 132, compose de la Suite | Rejoint un appel dès que quelqu'un active CC, envoie chaque voix à Kyutai et publie les sous-titres. |
| **Scribe** (`meeting-scribe`, `src/scribe` du dépôt) | chaque VM du Hub, profil compose `transcript` | Suit les appels des réunions du Hub : signale qui est présent, relaie au Hub les sous-titres et le chat, publie les réponses d'Ariane. Apparaît dans l'appel comme l'agent « Ariane », sans tuile. |
| **Backend du Hub** | chaque VM du Hub | Garde la réunion, crée le Doc de transcription au nom de l'organisateur, ferme une réunion vide passé sa fin prévue (Ariane l'inscrit dans le salon), prépare l'archive. |

**Activer sur un Hub.** Ajouter à `~/deploiement/suite.env` (600) :

- `SCRIBE_TOKEN` — jeton partagé entre le Hub et son scribe, généré sur la VM ;
- `DOCS_S2S_TOKEN` — le `DOCS_HUB_<ENV>_TOKEN` de la VM 132 ;
- `LIVEKIT_HUB_KEY` — `hub-staging` ou `hub-prod` ;
- `LIVEKIT_HUB_SECRET` — le `LIVEKIT_HUB_<ENV>_SECRET` de la VM 132.

`configurer.py` en tire les variables de Django (`MEETING_SCRIBE_TOKEN`,
`DOCS_BASE_URL`, `DOCS_SERVER_TO_SERVER_API_TOKEN`) et `scribe.local`, puis
`deployer.sh` lance le scribe. Sans ces quatre clés, le Hub marche, sans
transcriptions. Actif sur le staging et la prod depuis le 17 septembre.

**Côté Suite.** Meet a `ROOM_SUBTITLE_ENABLED=True` et l'agent `meet-agents`
(`STT_PROVIDER=kyutai`). LiveKit a une clé par Hub (`hub-local`, `hub-staging`,
`hub-prod`), révocable séparément. Docs accepte les jetons des trois Hub dans
`DJANGO_SERVER_TO_SERVER_API_TOKENS`.

**Archive.** Un membre du salon prouve son compte Matrix par un jeton OpenID :
Synapse sert la ressource `openid` (`docker/matrix/synapse/homeserver.yaml`), et le
Hub vérifie l'appartenance au salon par l'API d'administration de Synapse, avec le
jeton d'Ariane. Les réunions créées avant v0.3.0 n'ont ni archive ni
transcription.

**Kyutai dans le LXC 140.** `moshi-server` 0.6.4, compilé avec CUDA 12.4 (pilote
550). Configuration `/etc/kyutai/stt.toml`, clé `/etc/kyutai/api-key` (600),
environ 3 Go de VRAM à côté d'Ollama. Le timer `kyutai-surveillance` le relance si
le port ne répond plus ou si sa boucle de calcul meurt, au plus une fois toutes les
10 minutes. Snapshot Proxmox `avant-kyutai`. Scripts et configuration de référence
sur `marquis`, dans `/root/hack42-ollama/kyutai-*`.

```bash
ssh root@marquis
pct exec 140 -- systemctl status kyutai-stt
pct exec 140 -- journalctl -t kyutai-surveillance -n 20
ssh greg@192.168.1.132 'cd ~/suite && docker compose logs --tail 50 meet-agents'
ssh greg@192.168.1.131 'cd ~/hub && docker compose --profile transcript logs --tail 50 meeting-scribe'
```

## Tableau blanc des réunions

Depuis v0.4.0, la fenêtre de réunion ouvre un **Excalidraw** à côté de l'appel,
et depuis v0.5.0 il s'ouvre pour **tous les participants à la fois** : l'état
ouvert/fermé est écrit dans l'état de la réunion, que n'importe quel membre
peut changer.
La salle et la clé qui chiffre son dessin sont **dérivées de l'identifiant de la
réunion** : chaque participant calcule les mêmes, sans rien stocker de plus. Qui
peut rejoindre l'appel peut donc ouvrir son tableau.

| Pièce | Où | Rôle |
|---|---|---|
| `excalidraw` | chaque VM du Hub, port 9814 | L'application, servie par nginx. Image maison (`docker/excalidraw`), construite à partir de l'image officielle. |
| `excalidraw-room` | chaque VM du Hub, port 9815 | Le serveur de collaboration (Socket.IO). Il ne relaie que du chiffré. |
| Caddy | `board.<domaine>` | `/socket.io/*` vers 9815, le reste vers 9814. Les ports ne sont ouverts qu'à caddy-01. |

`configurer.py` écrit `MEETING_BOARD_BASE_URL=https://board.<domaine>` dans
`common.local`, remplace l'adresse de collaboration gravée dans l'image
(`WS_SERVER_URL`) et l'origine acceptée par le serveur (`CORS_ORIGIN`), puis
`deployer.sh` construit et démarre `excalidraw`. Sans `MEETING_BOARD_BASE_URL`,
le Hub affiche l'appel seul.

**Trois correctifs sont appliqués à l'image**, chacun vérifié à la construction,
qui échoue si une nouvelle version d'Excalidraw ne s'y prête plus :

1. l'adresse du serveur de collaboration, gravée à la compilation ;
2. la collaboration, qu'Excalidraw **désactive dans un cadre** — sans ça, chacun
   dessine seul, sur le tableau que son navigateur a gardé de la fois d'avant ;
3. le garde-fou « I'm not a pretzel! », qui remplace le tableau quand la page
   qui l'ouvre a la même adresse que lui, ce qui arrive après un rechargement
   dans le cadre. Son service worker est aussi remplacé par un script qui vide
   son cache et se retire, sinon les navigateurs gardent l'ancienne version.

Le Hub ajoute `?u=<nom>` à l'adresse du tableau, et l'image écrit ce nom là où
Excalidraw le lit (`username.js`) : les curseurs portent le nom des
participants au lieu d'un nom tiré au hasard.

**Dans l'archive.** À la clôture, le back attend `MEETING_BOARD_SAVE_DELAY`
(15 s par défaut, le temps que les tableaux encore ouverts enregistrent leurs
derniers traits), relit la scène chiffrée depuis `MEETING_BOARD_SCENES_URL` et
la déchiffre : elle devient `tableau-blanc.excalidraw` dans le ZIP. Ce magasin
de scènes est celui de l'image officielle d'Excalidraw (les scènes y sont
chiffrées, mais c'est la seule pièce qui sorte de nos machines). Les images
collées dans un tableau ne sont pas reprises.

```bash
curl -o /dev/null -w '%{http_code}\n' https://board.hack42-staging.duckdns.org/
ssh greg@192.168.1.131 'cd ~/hub && docker compose logs --tail 30 excalidraw-room'
```

## Documents des réunions

Depuis v0.6.0, un membre peut aussi **créer un document Docs vide** depuis une
réunion (`POST meetings/<slug>/documents/new/`), au nom de celui qui le
demande, par le jeton serveur à serveur déjà en place. Le Hub le liste avec la
réunion ; **le partage reste à faire dans Docs** : le Hub ne peut pas ouvrir
les droits, son jeton ne sait que créer.

Un vrai sélecteur (« choisir parmi mes documents ») n'est pas possible en
l'état : l'API de Docs ignore les jetons — elle authentifie une session de
navigateur — et Docs n'envoie pas d'en-tête d'autorisation d'origine pour le
Hub. Il faudrait modifier notre déploiement de Docs (origine autorisée et
cookies inter-sites), au prix de sa protection anti-CSRF.


Un membre peut joindre des fichiers à une réunion tant qu'elle n'est pas
clôturée (fiche de la réunion, bouton « + »). Le Hub les garde (table
`MeetingAttachment`, fichiers dans son stockage S3/MinIO) et les met dans
l'archive. Réglages : `MEETING_ATTACHMENT_MAX_BYTES` (20 Mo) et
`MEETING_ATTACHMENTS_MAX` (30 par réunion). Comme l'ordre du jour, ils sont en
clair côté serveur, même dans un salon chiffré : c'est ce qui permet l'archive.
Les documents d'un **salon**, eux, passent par Matrix et restent chiffrés quand
le salon l'est.

## Ollama des bots

Les bots du staging et de la prod écrivent avec `mistral:7b`, servi par Ollama
dans le LXC 140 `ollama-gpu` (192.168.1.128:11434, RTX 2080 Ti, 14 Go de RAM).
Les deux VM partagent ce GPU, avec Kyutai STT (voir plus haut).

**Quatre générations en parallèle.** Par défaut Ollama n'en traite qu'une : le
flux continu d'une VM affamait l'autre. Réglé par
`/etc/systemd/system/ollama.service.d/parallele.conf`
(`OLLAMA_NUM_PARALLEL=4`, environ 6,5 Go de VRAM sur 11).

**Surveillance et déblocage automatique.** Ollama peut se bloquer : l'API
répond, mais plus aucune génération ne sort et le GPU reste à 100 %. Seul un
redémarrage le débloque.

| Élément, dans le LXC 140 | Rôle |
|---|---|
| `/usr/local/bin/ollama-surveillance.sh` | Demande une vraie génération d'un token (90 s max). Après 3 échecs d'affilée, redémarre Ollama, au plus une fois toutes les 10 minutes. Ne fait rien si aucun modèle n'est chargé. |
| `ollama-surveillance.timer` | Lance la sonde chaque minute. |
| `/var/lib/ollama-surveillance/historique` | Date de chaque redémarrage automatique. |

Copie de référence sur `marquis`, dans `/root/hack42-ollama`, avec `parallele.conf`.

```bash
ssh root@marquis
pct exec 140 -- journalctl -t ollama-surveillance -n 20        # échecs et relances
pct exec 140 -- cat /var/lib/ollama-surveillance/historique    # relances passées
pct exec 140 -- systemctl list-timers ollama-surveillance.timer
pct exec 140 -- /usr/local/bin/ollama-surveillance.sh          # sonde à la main
pct exec 140 -- systemctl restart ollama                       # débloquer à la main
```

Côté bots, une génération en échec ne coûte qu'un message : le simulateur écrit
« Ollama indisponible » et continue (`ssh greg@192.168.1.131 ~/bots/logs.sh`).

## Ce que le déploiement change par rapport au Hub

Appliqué sur la VM à chaque passage, jamais commité :

- **Adresses publiques** au lieu de `localhost` : Keycloak, MAS, Synapse,
  frontend, et l'origine CSRF de Django.
- **Mots de passe de démo remplacés** : `/admin` est public, et la stack de dev
  le livre avec des mots de passe documentés.
- **Keycloak local arrêté** quand `suite.env` existe : l'identification passe par
  le Keycloak commun.
- **Traductions du backend compilées** : les `.mo` ne sont pas dans le dépôt.
  Django est relancé quand un catalogue change.
- **Scribe des réunions lancé** quand `scribe.local` existe.

## Pièges

- **Les réglages de test héritent de l'environnement** : Docs et le magasin de
  scènes des tableaux y sont coupés explicitement, après qu'un test a créé un
  vrai document sur le Docs déployé.
- **Changer de domaine** change le nom du serveur Matrix, gravé dans chaque
  identifiant. `deployer.sh` refuse et demande une remise à zéro manuelle.
- **Supprimer `etat/installe`** relance un bootstrap complet, qui vide la base.
- **`make run-matrix` arrête le frontend** en passant par `make stop` :
  `deployer.sh` le relance.
- **`createbuckets` sort en code 1** à chaque relance, le bucket existant déjà :
  sans conséquence.
- **L'image du frontend pèse 7 Go.** Si le disque manque :
  `docker builder prune -f`.
- **Docs refuse de démarrer** si `EXTERNAL_API` est écrit en JSON : c'est un
  dictionnaire Python, `True` et non `true`.
- **Meet répond 404 sur `/external-api`** sans `EXTERNAL_API_ENABLED=True`, et
  « User not found » sans `OIDC_FALLBACK_TO_EMAIL_FOR_IDENTIFICATION=True` et
  `OIDC_USER_SUB_FIELD_IMMUTABLE=False`.
- **Docs en 400 ou Meet en 502 après un `docker compose up -d`** qui recrée des
  backends : les nginx des fronts gardent les anciennes adresses. `installer.sh`
  relance `docs-frontend`, `meet-frontend` et `accounts-nginx` ; à la main,
  `docker compose restart docs-frontend meet-frontend accounts-nginx`.
- **Le backend Meet reste « starting »** sans `user: "1000"` dans le compose :
  Docker refuse d'y lancer le test de santé.
- **quay.io tombe parfois en 502** : `installer.sh` continue avec les images déjà
  présentes.
- **Les bots se taisent alors qu'Ollama « répond »** : `/api/tags` reste rapide
  même quand Ollama est bloqué, et son journal ne note une requête qu'une fois
  finie. Tester une génération (la sonde de surveillance le fait).
- **Pas de sous-titres, « Error in _stt_pump » dans `meet-agents`** : l'adresse de
  Kyutai doit être complète, `ws://192.168.1.128:8089/api/asr-streaming`.
- **Kyutai « named symbol not found »** : la 2080 Ti n'a pas de noyaux bf16, d'où
  `dtype_override = "f16"`. Les erreurs `send_loop` du journal ne concernent
  qu'une connexion fermée.
- **Docs répond 401 au jeton d'un Hub** : la variable s'appelle
  `DJANGO_SERVER_TO_SERVER_API_TOKENS`, avec le préfixe `DJANGO_`.
- **Modifier `deployer.sh` pendant qu'il tourne** casse le passage en cours :
  prendre le verrou (`exec 9>~/deploiement/etat/verrou; flock 9`) et remplacer le
  fichier par un `mv`.
- **« Update branch » sur une PR** peut résoudre un conflit du CHANGELOG en
  supprimant les entrées de la branche : `check-changelog` échoue alors.
- **Le tableau blanc reste vide ou affiche « I'm not a pretzel! »** : le
  navigateur sert l'ancienne image depuis le cache de son service worker.
  Rechargement forcé, ou vider les données du site `board.<domaine>`.
- **Pas de tableau dans l'archive** : le dessin n'a jamais été enregistré si la
  collaboration ne démarre pas (voir les correctifs de l'image), et les réunions
  clôturées avant v0.4.0 n'en ont pas.
