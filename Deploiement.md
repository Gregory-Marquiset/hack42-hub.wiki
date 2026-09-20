# Déploiement

Les scripts de déploiement vivent sur les VM, hors du dépôt : ils ne
concernent que notre installation.

## Les trois environnements

Les quatre machines ont été refaites les 19 et 20 septembre 2026 : 6 Go de RAM
chacune, et des disques de 40 Go (30 pour la Suite) au lieu de 100.

| | Adresse | VM | Suit |
|---|---|---|---|
| **hackathon** | https://hub.hack42-le-hub.duckdns.org | 134 `hack-lehub` (192.168.1.134) | la branche `hackathon`, figée |
| **staging** | https://gmarquis-hub-staging.duckdns.org | 135 `hub-staging` (192.168.1.135) | la branche `main` |
| **prod** | https://gmarquis-hub-prod.duckdns.org | 136 `hub-prod` (192.168.1.136) | le dernier tag `v*` |
| **Suite** | https://gmarquis-hub-suite.duckdns.org | 137 `hub-suite` (192.168.1.**132**) | Keycloak, Docs, Meet, LiveKit |

La Suite garde l'adresse 192.168.1.132 de la machine qu'elle remplace : la Bbox
y redirige les ports média de LiveKit, et cette redirection ne se change pas
depuis nos scripts. Son numéro de VM (137) et son adresse (.132) ne se
suivent donc pas.

Chaque Hub expose aussi `matrix.` (Synapse), `mas.` (MAS) et `board.` (le
tableau blanc des réunions) devant son adresse.

**Les trois Hub portent le même monde**, monté à neuf sur chacun : l'espace
« Pôle logiciels — DINUM » et ses dix salons avec leurs icônes, vingt comptes de
bots (nom français, avatar tiré de leurs initiales) et les seize comptes de
l'équipe et de démonstration, créés d'avance. Six salons portent des documents
et des réunions passées avec leurs archives ; les quatre autres se remplissent
au fil des bots, qui écrivent un message toutes les cinq minutes.

- **hackathon** est la version présentée au jury, avec la visite guidée et le
  nom « Le Hub » dans le panneau. Sa vitrine, un site statique, est à la
  racine : https://hack42-le-hub.duckdns.org.
- Le nom de serveur Matrix de chaque Hub est désormais son adresse publique.
  Il est gravé dans chaque identifiant : le changer impose une base neuve.

## Publier

```bash
git push origin main                      # staging, dans les 2 minutes
git tag v0.7.0 && git push origin v0.7.0  # prod, dans les 2 minutes
```

La branche `hackathon` ne bouge que pour la vitrine (par PR vers `hackathon`).

Chaque VM interroge le fork toutes les deux minutes et se met à jour seule.
Pas de runner GitHub : le fork est public, et un runner auto-hébergé y
exécuterait le code de n'importe quelle PR sur notre serveur.

Les sources sont montées dans les conteneurs : un changement de code s'applique
sans reconstruire. Une dépendance modifiée (`package.json`, `yarn.lock`,
`pyproject.toml`, `uv.lock`, un `Dockerfile`) reconstruit les images, ce qui
prend quelques minutes.

Un tag posé juste après un passage du timer attend le passage suivant : la
prod ne déploie pas plus vite que ses deux minutes.

## Suivre un déploiement

Sur GitHub, la section **Deployments** de la page du dépôt montre le commit
déployé sur chaque environnement, son état et un lien vers le site. Le détail :

```bash
ssh greg@192.168.1.135 journalctl -u hub-deploiement -f   # staging
ssh greg@192.168.1.136 journalctl -u hub-deploiement -f   # prod
ssh greg@192.168.1.134 journalctl -u hub-deploiement -f   # hackathon
```

Un déploiement dont la vérification échoue n'est pas marqué comme fait : le
passage suivant réessaie. Pour forcer un redéploiement du même commit :

```bash
ssh greg@192.168.1.135 'FORCER=1 ~/deploiement/deployer.sh staging gmarquis-hub-staging.duckdns.org'
ssh greg@192.168.1.134 'FORCER=1 ~/deploiement/deployer.sh hackathon hub.hack42-le-hub.duckdns.org'
```

Le troisième argument est le nom du serveur Matrix, quand il diffère de
l'adresse publique. `deployer.sh` refuse de changer le nom du serveur d'une
installation existante : il faudrait une base Matrix neuve.

## Sur chaque VM

| Chemin | Rôle |
|---|---|
| `~/deploiement/deployer.sh` | Récupère le code, configure, démarre ou met à jour, vérifie, prévient GitHub. Lancé par le timer systemd `hub-deploiement`. |
| `~/deploiement/configurer.py` | Remplace `localhost` par les adresses publiques dans `~/hub`. Rejoué à chaque déploiement. |
| `~/deploiement/suite.env` | Branche le Hub sur le Keycloak commun de la Suite, et active les transcriptions des réunions (voir plus bas). |
| `~/deploiement/bots.env` | Secrets de l'assistant Ariane : jetons du service d'application, jeton d'administration Matrix du compte `veilleur`, clé Albert. |
| `~/deploiement/matrix-devs-locaux` | Fichier vide, sur la VM du staging seulement : le MAS du staging accepte aussi le retour vers `http://localhost:9800`, pour qu'un front lancé sur un PC de dev se connecte au Matrix du staging. |
| `~/deploiement/comptes.sh` | Crée des comptes dans le Keycloak local du Hub ; inutilisé tant que `suite.env` existe. |
| `~/hub/env.d/development/scribe.local` | Réglages du scribe des réunions, écrits par `configurer.py` (600). Sans eux, le scribe n'est pas lancé. |
| `~/deploiement/etat/` | Commit déployé, nom du serveur Matrix, marqueurs du premier déploiement. |
| `~/hub` | Clone du fork, remis sur la cible à chaque passage : ne rien y modifier à la main. |
| `~/vitrine` | VM 134 seulement : le site statique de la vitrine, servi sur le port 9820. |
| `~/deploiement/nettoyage.sh` | Sur les trois Hub : ménage de nuit (timer `hub-nettoyage`, 4 h 20) — images et cache Docker, historique Matrix et médias de plus de 30 jours, VACUUM des bases, journaux ramenés à 14 jours. `--sec` montre sans rien supprimer. |
| `~/bots` | Sur les trois Hub : les vingt bots (dépôt privé `hack42-bots`). `./start.sh`, `./stop.sh`, `./logs.sh` ; rythme dans `simu/.env` (`WORKERS=1`, `PAUSE_MIN_S=240`, `PAUSE_MAX_S=360`), soit un message toutes les cinq minutes pour tout le Hub. |

Secrets, hors dépôt, en droits 600 :

- `~/hub-identifiants.txt` — mots de passe générés pour remplacer ceux de la
  stack de dev (superutilisateur Django) ;
- `~/hub-github-token` — jeton GitHub à grain fin, limité au dépôt et à la
  permission *Deployments*. Sans lui, le déploiement marche mais n'apparaît pas
  sur GitHub. Il expire vers le 14 octobre.

**Repartir de zéro.** `remise_a_zero.sh` (copie de référence sur marquis, dans
`/root/hack42-deploiement`) vide une VM du Hub : conteneurs, volumes, données
Matrix et fichiers de l'état. Le déploiement suivant refait tout, bootstrap
compris. Le compte `veilleur` d'Ariane se recrée ensuite avec `mas-cli` (voir
[[Developper]]).

## La Suite : Keycloak commun, Docs et Meet

Sur la VM 137 `hub-suite` (adresse 192.168.1.132), dans `~/suite`, partagée par
les trois Hub. Voir aussi [[Developper]].

Elle a été refaite le 20 septembre : machine neuve, puis copie des bases
Keycloak, Docs et Meet et du stockage MinIO, services arrêtés le temps du
transfert (une dizaine de minutes). Les comptes, leurs identifiants Keycloak
et les documents ont suivi.

| Service | Adresse | Port sur la VM |
|---|---|---|
| Keycloak commun (realm `lasuite`) | https://auth.gmarquis-hub-suite.duckdns.org | 8080 |
| Docs v5.6.1 | https://docs.gmarquis-hub-suite.duckdns.org | 8081 |
| Meet v1.31.0 | https://meet.gmarquis-hub-suite.duckdns.org | 8082 |
| LiveKit v1.13.7 | https://livekit.gmarquis-hub-suite.duckdns.org | 7880, média 7883/tcp et 7884/udp |
| Agent de sous-titres de Meet (`meet-agents`) | aucune : il rejoint les appels | — |

People et Mon compte ont été retirés le 19 septembre.

**Les trois Hub s'identifient par ce Keycloak**, chacun avec ses clients
`hub-<env>` et `matrix-auth-<env>` (`hackathon`, `staging`, `prod`, et `local`
pour les postes de dev). Sur chaque VM du Hub, `~/deploiement/suite.env` (600)
porte le domaine de la Suite et les secrets de ses deux clients ;
`configurer.py` le lit, et Django et MAS pointent alors sur le realm `lasuite`.
Tant que ce fichier existe, `deployer.sh` arrête le Keycloak local du Hub.

Les e-mails des comptes restent en `@hack42-suite.duckdns.org` : ce ne sont que
des identifiants, et la recherche d'utilisateurs du Hub compare les domaines
d'e-mail. Ne pas relancer `meet-applications.sh` sans y penser : il restreint les
applications Meet au domaine de la Suite.

**Accès.** Chaque application demande une connexion. Pas d'inscription libre,
verrou d'un quart d'heure après dix échecs. **La console d'administration de
Keycloak ne sort plus sur Internet** (404 sur `/admin` et le realm `master`) :
elle reste joignable depuis le LAN, sur http://192.168.1.132:8080/admin/. Les
`/admin` de Docs, Meet et des Hub restent derrière leur propre connexion. Les
mots de passe d'administration ne sont pas ici : demander à Greg.

```bash
ssh greg@192.168.1.132
cd ~/suite
docker compose ps                       # état
docker compose logs -f meet-backend     # journaux d'un service
./installer.sh                          # tout remettre en place, reprenable
./keycloak-lasuite.sh                   # réappliquer realm, clients et comptes
```

Secrets, sur la VM de la Suite uniquement, en droits 600 :

- `~/suite/.env` — mots de passe des bases, secrets de Docs, Meet, LiveKit, et
  secrets de tous les clients Keycloak ; pour chaque Hub, la clé LiveKit de son
  scribe (`LIVEKIT_HUB_<ENV>_SECRET`) et son jeton serveur à serveur pour Docs
  (`DOCS_HUB_<ENV>_TOKEN`) ;
- `~/suite/meet-applications.env` — identifiants et secrets des applications
  Meet, une par Hub (`hub-hackathon`, `hub-staging`, `hub-prod`, `hub-local`) ;
- `~/suite-comptes.txt` — les comptes (`login|prénom|nom|mot de passe`) ;
- `~/hack42-admins.txt` — les accès d'administration.

`./keycloak-lasuite.sh` ajoute aussi `first_name`, `last_name` et `usual_name` au
scope `profile` : sans eux, le Hub, Docs et Meet créent les comptes avec un nom
vide.

**Réseau.** Pare-feu Proxmox de la VM de la Suite : SSH depuis le LAN, ports
d'application depuis Caddy et les VM du Hub, média LiveKit depuis Internet. La
Bbox redirige 7883/tcp et 7884/udp vers 192.168.1.132.

## Réunions : sous-titres et transcriptions

Depuis v0.3.0, une réunion lancée depuis le Hub a des sous-titres en direct, une
transcription enregistrée dans Docs, une clôture automatique, une archive
téléchargeable, et Ariane répond dans le chat de l'appel. Quatre pièces :

| Pièce | Où | Rôle |
|---|---|---|
| **Kyutai STT** (`moshi-server`, modèle `stt-1b-en_fr`) | LXC 140, port 8089, service `kyutai-stt` | Transcrit l'audio en direct, en français et en anglais, sur le GPU. |
| **Agent de sous-titres** (`meet-agents`) | VM de la Suite, dans son compose | Rejoint un appel dès que quelqu'un active CC, envoie chaque voix à Kyutai et publie les sous-titres. |
| **Scribe** (`meeting-scribe`, `src/scribe` du dépôt) | chaque VM du Hub, profil compose `transcript` | Suit les appels des réunions du Hub : signale qui est présent, relaie au Hub les sous-titres et le chat, publie les réponses d'Ariane. Apparaît dans l'appel comme l'agent « Ariane », sans tuile. |
| **Backend du Hub** | chaque VM du Hub | Garde la réunion, crée le Doc de transcription au nom de l'organisateur, ferme une réunion vide passé sa fin prévue (Ariane l'inscrit dans le salon), prépare l'archive. |

**Activer sur un Hub.** Ajouter à `~/deploiement/suite.env` (600) :

- `SCRIBE_TOKEN` — jeton partagé entre le Hub et son scribe, généré sur la VM ;
- `DOCS_S2S_TOKEN` — le `DOCS_HUB_<ENV>_TOKEN` de la Suite ;
- `LIVEKIT_HUB_KEY` — `hub-staging` ou `hub-prod` ;
- `LIVEKIT_HUB_SECRET` — le `LIVEKIT_HUB_<ENV>_SECRET` de la Suite.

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
ssh greg@192.168.1.135 'cd ~/hub && docker compose --profile transcript logs --tail 50 meeting-scribe'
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
curl -o /dev/null -w '%{http_code}\n' https://board.gmarquis-hub-staging.duckdns.org/
ssh greg@192.168.1.135 'cd ~/hub && docker compose logs --tail 30 excalidraw-room'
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

## Ollama (LXC 140)

Les bots tournent sur les **trois Hub**, à un message toutes les cinq minutes
chacun. Ils écrivent avec
`mistral:7b`, servi par Ollama dans le LXC 140 `ollama-gpu`
(192.168.1.128:11434, RTX 2080 Ti, 14 Go de RAM). Le GPU calcule aussi les
sous-titres des réunions (Kyutai STT, voir plus haut).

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
  relance `docs-frontend` et `meet-frontend` ; à la main,
  `docker compose restart docs-frontend meet-frontend`.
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
