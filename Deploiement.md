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
| `~/deploiement/comptes.sh` | Crée les comptes de l'équipe et de démo dans Keycloak. |
| `~/deploiement/etat/` | Commit et domaine déployés, marqueurs du premier déploiement. |
| `~/hub` | Clone du fork, remis sur la cible à chaque passage : ne rien y modifier à la main. |

Secrets, hors dépôt, en droits 600 :

- `~/hub-comptes.txt` — logins et mots de passe des comptes, lus par `comptes.sh` ;
- `~/hub-identifiants.txt` — mots de passe générés pour remplacer ceux de la
  stack de dev (Keycloak `hub`, superutilisateur Django) ;
- `~/hub-github-token` — jeton GitHub à grain fin, limité au dépôt et à la
  permission *Deployments*. Sans lui, le déploiement marche mais n'apparaît pas
  sur GitHub. Il expire vers le 14 octobre.

## Ce que le déploiement change par rapport au Hub

Appliqué sur la VM à chaque passage, jamais commité :

- **Adresses publiques** au lieu de `localhost` : Keycloak, MAS, Synapse,
  frontend, et l'origine CSRF de Django.
- **Mots de passe de démo remplacés** : Keycloak et `/admin` sont publics, et la
  stack de dev les livre avec des mots de passe documentés.
- **Console d'administration Keycloak bloquée** dans Caddy (`/admin`,
  `/realms/master`), pour la même raison.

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
