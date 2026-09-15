# Déploiement

Les scripts de déploiement vivent sur les VM, hors du dépôt : ils ne
concernent que notre installation.

## Les deux environnements

| | Adresse | VM | Suit |
|---|---|---|---|
| **prod** | https://hack42-hub.duckdns.org | 130 `hack-prod-01` | le dernier tag `v*` |
| **staging** | https://hack42-staging.duckdns.org | 131 `hack-staging-01` | la branche `main` |

Chaque environnement expose aussi `auth.` (Keycloak), `matrix.` (Synapse) et
`mas.` (MAS) devant son domaine.

## Publier

Les branches du hackathon partent directement du `main` du fork et y reviennent
par PR : pas de branche intermédiaire, pas de base `upstream/main`.

```bash
git push origin main                      # staging, dans les 2 minutes
git tag v0.2.0 && git push origin v0.2.0  # prod, dans les 2 minutes
```

Chaque VM interroge le fork toutes les deux minutes et se met à jour seule.
Pas de runner GitHub : le fork est public, et un runner auto-hébergé y
exécuterait le code de n'importe quelle PR sur notre serveur.

Les sources sont montées dans les conteneurs : un changement de code s'applique
sans reconstruire. Une dépendance modifiée (`package.json`, `yarn.lock`,
`pyproject.toml`, `uv.lock`, un `Dockerfile`) reconstruit les images, ce qui
prend quelques minutes.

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
| `~/deploiement/suite.env` | Branche le Hub sur le Keycloak commun de la Suite (voir plus bas). |
| `~/deploiement/matrix-devs-locaux` | Fichier vide, sur la VM 131 seulement : le MAS du staging accepte aussi le retour vers `http://localhost:9800`, pour qu'un front lancé sur un PC de dev se connecte au Matrix du staging et à ses bots. |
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
  secrets de tous les clients Keycloak ;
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

## Ollama des bots

Les bots du staging et de la prod écrivent avec `mistral:7b`, servi par Ollama
dans le LXC 140 `ollama-gpu` (192.168.1.128:11434, RTX 2080 Ti). Les deux VM
partagent ce GPU.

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

## Pièges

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
