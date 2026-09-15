# Objectif

Challenge LaSuite x 42 Oléron, 14-18 septembre 2026.
Équipe: matorgue, michen, aykrifa, lnunez, gmarquis, cdutel.

On part du **Hub** de La Suite (`suitenumerique/hub`, « meet + chat ») et on le pousse vers un modèle type Discord, avec une vraie gestion de réunion. Ce qui compte, c'est que ça tourne le vendredi.

Neuf chantiers. Pour chacun: ce qui existe déjà dans le Hub, ce qu'on construit, et le piège à connaître.

skill libs officiel a utiliser absolument https://github.com/etalab-ia/skills

### Où on travaille

- Le code: le fork [`Gregory-Marquiset/hack42-hub`](https://github.com/Gregory-Marquiset/hack42-hub).
- **Les branches du hackathon partent directement du `main` du fork**, et y reviennent par PR. Pas de branche intermédiaire, pas de base `upstream/main`.
- `main` part tout seul sur le staging, un tag `v*` sur la prod: voir [[Deploiement]]. Pour essayer: [[Tester]].

### Le Hub en deux mots

- **Front**: Next.js, dans `src/frontend/apps/hub`. Il parle à Matrix par `matrix-js-sdk`, derrière une interface: `features/drivers/Driver.ts`, implémentée par `features/drivers/implementations/MatrixDriver.ts`. Les écrans du chat sont dans `features/chat`. Il utilise déjà le UI kit de La Suite.
- **Back**: Django, dans `src/backend`. Presque vide aujourd'hui: utilisateurs, configuration, connexion OIDC.
- **Matrix**: un Synapse de développement (`docker/matrix/synapse`), qui délègue l'authentification à MAS, lui-même branché sur Keycloak.
- **Ce qu'il sait déjà faire**: conversations directes et de groupe, fils, réactions, édition et suppression, indicateur de saisie, favoris, non-lus, invitations, notifications du navigateur avec son, recherche de conversations (Cmd+K).
- **Ce qu'il n'a pas**: les espaces, le chiffrement de bout en bout (issue Hub #29, les conversations sont en clair aujourd'hui), les liens vers un message, les widgets, le réglage des notifications.

---

## 1. L'affichage est brouillon

Le Hub montre une seule liste de conversations. Pas d'espaces, pas de salons rangés, et un salon public se mélange aux conversations privées.

**Ce qui existe.** Le modèle est natif dans Matrix: les Spaces sont les espaces, les rooms les salons, les threads les fils. Le Hub gère déjà les fils. Rien à inventer côté serveur.

**Ce qu'on construit.** Uniquement du front: un panneau qui sépare nettement espaces, salons et fils, et les conversations privées un-à-un ou petit groupe sorties de l'arborescence, comme des MP.

**Le piège.** Deux. Le Hub décide qu'une conversation est directe **en comptant ses membres** (`matrixRoomMapping.ts`): un salon à deux passe pour un MP. Et on doit utiliser leur DA: les [components](https://suitenumerique.github.io/ui-kit/?path=/docs/components-button--docs), la [typographie](https://www.info.gouv.fr/marque-de-letat/la-typographie) et l'[UI kit](https://www.figma.com/community/file/1562860630562131728/lasuite-ui-kit) figma.

**La marche à suivre.**
1. Hiérarchie de l'espace: `GET /_matrix/client/v1/rooms/{espace}/hierarchy` (`getRoomHierarchy` dans le SDK). Le sync la donne déjà, l'appel ne sert qu'au premier rendu.
2. Reconnaître un MP: l'account data `m.direct` de l'utilisateur liste ses conversations un-à-un. C'est la seule source fiable, à mettre à la place du comptage des membres.
3. Fils d'un salon: déjà exposés par le driver (`getChatThreads`).
4. Ajouter espaces et salons à l'interface `Driver`, les implémenter dans `MatrixDriver`, puis rendre les trois niveaux avec les composants du UI kit. Rien à écrire côté serveur.

---

## 2. Aucune gestion de réunion (Mickael)

Aujourd'hui on lance une visio et c'est tout. Pas de planification, pas d'ordre du jour, et tout se perd une fois la réunion finie.

**Ce qui existe.** Meet (Visio) fait déjà caméra, partage d'écran, audio, chat, transcription, diarisation et résumé par IA, en production: on ne le refait pas. Le Hub a ouvert l'issue #38, « Start / join a meeting tool »: le besoin est reconnu, rien n'est fait.

**Ce qu'on construit.** Un bouton dans le salon et en privé qui ouvre une réunion planifiée: date, heure, invitations, ordre du jour, documents joints. Un salon temporaire dédié. Excalidraw et le partage de documents pendant la réunion. Après: le chat reste ouvert un temps défini, le transcript et une synthèse arrivent, puis tout se clôt et devient téléchargeable en archive.

**Le piège.** Meet n'expose pas l'état d'une réunion en cours ou terminée. C'est documenté comme bloquant dans le projet Hub de la DINUM. Notre clôture automatique ne pourra donc pas s'appuyer dessus: on la pilotera par un minuteur côté salon. Et le Hub n'affiche pas de widgets: ce qu'Element sait faire, il faudra le rendre nous-mêmes.

**La marche à suivre.**
1. Créer le salon temporaire: `POST /createRoom`, en salon privé sur invitation, comme le Hub crée ses groupes (`preset: private_chat`).
2. Poser la réunion comme **événement d'état** maison: `PUT /rooms/{id}/state/fr.gouv.hub.meeting/` avec date, ordre du jour, documents, statut. L'état est répliqué à tous les membres par le sync, sans base de données à nous.
3. Inviter: `POST /rooms/{id}/invite`.
4. Meet et Excalidraw: poser l'adresse dans l'état du salon (`im.vector.modular.widgets` reste le format standard) et l'afficher dans un panneau du Hub, en iframe.
5. Clôturer: minuteur côté client, puisque Meet ne dit pas quand la réunion finit. À l'échéance, passer le statut à `termine` et verrouiller le salon en relevant `events_default` dans `m.room.power_levels`.
6. Archiver: paginer `GET /rooms/{id}/messages` et sérialiser le tout en un fichier.

---

## 3. Pas d'API pour créer salons et fils

On passe aujourd'hui par des comptes « bot » (nos bots de démo ont chacun un jeton émis à la main par MAS). Ça marche, mais ça ne s'automatise pas.

**Ce qui existe.** L'API Matrix client-server sait déjà créer des salons et des fils. Le problème n'est pas l'API, c'est la façon dont on s'y branche.

**Ce qu'on construit.** Un **Application Service** Matrix: un service déclaré côté Synapse, avec son jeton, qui agit sans compte utilisateur. C'est le mécanisme prévu pour ça. Plus une petite API métier par-dessus, pour créer un salon, inviter, et lancer les commandes utiles.

**Le piège.** Le Synapse du Hub délègue l'authentification à MAS. Un Application Service y reste possible, mais c'est la première chose à vérifier, avant d'écrire la suite.

**La marche à suivre.**
1. Écrire le registre YAML de l'AS : `id`, `as_token`, `hs_token`, `sender_localpart`, et les `namespaces` de comptes et de salons qu'il pilote.
2. Le déclarer dans `app_service_config_files` de `docker/matrix/synapse/homeserver.yaml`, puis redémarrer Synapse.
3. L'AS appelle ensuite les endpoints Matrix habituels avec son `as_token`, et ajoute `?user_id=` pour agir au nom d'un compte de son namespace sans mot de passe et sans connexion.
4. Poser par-dessus une petite API métier: créer un salon, inviter, lancer une commande. Le back Django du Hub est l'endroit naturel. C'est elle que le front appelle, jamais Matrix directement.

---

## 3bis. Le Hub est fermé aux autres outils

Une alerte de supervision, un ticket, un déploiement: rien n'arrive dans le Hub tout seul. Et inversement, une application externe ne peut pas réagir à ce qui se dit dans un salon. Même d'une conversation à l'autre, rien ne circule: le Hub n'a pas de lien vers un message.

**Ce qui existe.** Deux sens, un seul mécanisme. Pour l'entrant, `matrix-hookshot` (matrix-org) est le pont de référence: une adresse de webhook par salon, et une fonction de mise en forme par source. Pour le sortant, un Application Service reçoit déjà de Synapse tous les événements de ses salons. Dans les deux cas, c'est un **Application Service**: ce chantier repose sur le [3](#3-pas-dapi-pour-créer-salons-et-fils).

**Ce qu'on construit.** Entrant: une adresse de webhook qu'on colle dans Alertmanager, Grafana ou GitLab, et l'alerte arrive formatée dans le salon d'astreinte. Sortant: un abonnement « tel salon, tel type de message → telle adresse externe ».

**Le piège.** Le chiffrement, même s'il n'est pas encore là. Les salons du Hub sont en clair aujourd'hui, mais le chiffrement de bout en bout arrive (#29): dans un salon chiffré, l'Application Service devra chiffrer lui-même, derrière deux options expérimentales de Synapse. Et une tempête d'alertes noie un salon en une minute, il faut regrouper avant de poster.

**La marche à suivre.**
1. Réutiliser l'Application Service du chantier 3, ou déployer `matrix-hookshot` qui en est un: même registre YAML, même déclaration dans `homeserver.yaml`.
2. Entrant: exposer `POST /webhook/{jeton}` derrière Caddy. Le jeton, unique par salon, fait office d'authentification: une adresse devinable serait un canal ouvert vers les agents publics.
3. Mettre en forme selon la source: Alertmanager envoie `alerts[]` avec `status`, `labels` et `annotations`, on en tire gravité, résumé et lien. Puis `PUT /rooms/{id}/send/m.room.message/{txn}` au nom de l'AS.
4. Regrouper: une alerte qui boucle doit **éditer** son message (`m.replace`) au lieu d'en poster un nouveau, et une résolution répondre dans le fil de l'alerte d'origine.
5. Sortant: Synapse pousse les événements par `PUT /_matrix/app/v1/transactions/{txnId}`; l'AS filtre selon les abonnements et relaie en `POST` vers l'adresse externe, signé HMAC pour que le destinataire puisse vérifier l'origine.
6. Salons chiffrés, le jour où ils arrivent: activer `msc2409_to_device_messages_enabled` et `msc3202_transaction_extensions` dans `experimental_features`, puis donner un appareil à l'AS, la même logique que nos bots en MP. Pour la démo, un salon d'astreinte public évite ce détour.

### Citer un message d'un salon dans un MP

On colle en MP le lien d'un message publié dans un salon, et le destinataire voit le message cité, pas une adresse.

**Ce qui existe.** Rien dans le Hub: pas de lien vers un message, pas de transfert. Le format existe dans Matrix (`https://matrix.to/#/<salon>/<événement>`). Et le serveur fait déjà respecter les droits, vérifié sur Synapse: `GET /rooms/{salon}/event/{événement}` rend le message à un membre du salon (200) et répond `404 Event not found` à un non-membre, sans même confirmer que le message existe.

**Ce qu'on construit.** Une action « copier le lien du message ». Dans le MP, le client repère le lien, va chercher l'événement avec le jeton **du destinataire**, le déchiffre sur place s'il le faut et l'affiche comme une citation: auteur, salon, date, extrait, et un clic qui ouvre le message dans son fil.

**Le piège.** Les droits, et bientôt le chiffrement. Le serveur ne lit pas le message cité à la place du destinataire: tout se passe dans son client. Trois cas à afficher franchement. Membre: la citation. Membre arrivé après le message, une fois les salons chiffrés: en général il n'a pas les clés, le message reste illisible. Non-membre: rien, et c'est voulu.
Tentation à écarter: recopier le texte cité dans le MP pour que ça marche toujours. Le texte sortirait de son salon vers quelqu'un qui n'y a pas droit. C'est le rôle du transfert, un geste explicite, pas celui d'un aperçu automatique.

**La marche à suivre.**
1. Ajouter « copier le lien » au menu d'un message, au format `matrix.to`.
2. Repérer le lien dans le corps du MP, forme `/#/<salon>/<événement>`.
3. Côté destinataire, `GET /_matrix/client/v3/rooms/{salon}/event/{événement}`. 200, on a l'événement. 404, afficher « message non accessible », sans rien révéler de plus.
4. Événement de type `m.room.encrypted`: le déchiffrer avec les clés locales, le SDK sait le faire. Échec, afficher « message chiffré, clés indisponibles ».
5. Rendre la carte de citation avec les composants du UI kit. Le clic ouvre le salon au bon endroit par `GET /rooms/{salon}/context/{événement}`, le même appel qu'au chantier 7.
6. Mettre en cache par identifiant d'événement, et invalider si le message est modifié (`m.replace`) ou supprimé (rédaction): une citation ne doit pas survivre à l'original.

---

## 4. Les droits sont figés

Création et suppression sont le même droit, donc impossible d'autoriser l'un sans l'autre. Et un administrateur le reste à vie: personne ne peut le démettre, pas même celui qui a créé le salon.

**Ce qui existe.** Matrix gère les droits par niveaux de pouvoir (0 à 100) et par type d'événement. Séparer création et suppression est donc possible dans le protocole. Côté Hub, les réglages de groupe et la gestion des membres sont des issues ouvertes (#33, #34): rien n'est construit.

**Ce qu'on construit.** Un module Synapse, qui sépare les droits et permet au créateur d'un salon de retirer le statut administrateur. Plus, côté Hub, l'écran qui s'en sert.

**Le piège.** Synapse **interdit de rétrograder quelqu'un de niveau égal ou supérieur**. C'est le protocole. Ça se contourne côté serveur, jamais côté client.

**La marche à suivre.**
1. Module Python branché sur le callback `check_event_allowed` des *third-party rules*.
2. Y intercepter les événements `m.room.power_levels`, et seulement eux.
3. Lire le créateur du salon dans `m.room.create`, le comparer à l'auteur de la modification.
4. Laisser passer la rétrogradation quand l'auteur est le créateur: c'est précisément le cas que Synapse refuse entre niveaux égaux.
5. Séparer création et suppression en donnant un niveau distinct par type d'événement dans le champ `events` des power levels.
6. Déclarer le module dans le bloc `modules:` de `docker/matrix/synapse/homeserver.yaml`, et monter son code dans le conteneur Synapse (`compose.matrix.yml`).

---

## 5. Les notifications sont confuses (Laura mais voir)

On ne sait pas ce qui déclenche quoi, ni comment le régler.

**Ce qui existe.** Le Hub affiche déjà des notifications du navigateur, avec un son, et gère les non-lus. Mais il ne lit ni ne modifie les règles de notification de Matrix: impossible de régler quoi que ce soit. La DINUM a les issues ouvertes (#49 Notifications, #43 Unread management).

**Ce qu'on construit.** De la clarification d'interface: voir qui, où et quoi, simple, efficace et clair.

**Le piège.** Aucun.

**La marche à suivre.**
1. Lire l'existant: `GET /_matrix/client/v3/pushrules/` rend toutes les règles, rangées par portée et par type.
2. Traduire chaque règle en une phrase lisible: ce qui la déclenche, dans quel salon, quel effet. C'est là qu'est tout le travail, pas dans l'API.
3. Modifier: `PUT /pushrules/global/{kind}/{id}/enabled` pour activer ou couper, `/actions` pour changer l'effet.
4. Brancher les notifications du navigateur du Hub (`useChatNotifications.ts`) sur ces règles, pour que ce qui s'affiche corresponde à ce qui est réglé.

---

## 6. On ne sait pas qui est qui, ni qui est là (Laura)

Pas d'indicateur de disponibilité, et rien qui dise la fonction des gens.

**Ce qui existe.** Matrix gère la présence nativement, et le Synapse du Hub ne la désactive pas. Le Hub, lui, ne l'affiche pas. Regarde aussi la commande `p-e lié` qui récupère la géolocalisation.

**Ce qu'on construit.** Un statut disponible/absent/occupé, et un encart de fonction à côté du nom: « CTO DINUM », « RH MASA », « stagiaire MINARM ».

**Le piège.** La fonction n'est nulle part dans Matrix, il faut une source: l'annuaire `suitenumerique/people`, déployé chez nous sur la VM 131. Et son API demande un jeton OAuth2: il ne doit pas finir dans le navigateur.

**La marche à suivre.**
1. Présence: `PUT /_matrix/client/v3/presence/{userId}/status` pour publier, et le sync la rapporte pour les autres.
2. Fonction: l'annuaire `people` l'expose sur `GET /api/v1.0/contacts/`, avec poste, service et organisation. L'appeler depuis le back Django du Hub, qui garde le jeton, et exposer une route au front.
3. Rapprocher les deux mondes par l'identifiant Matrix que porte la fiche (`customFields.matrix`). Nos 100 bots de démo ont déjà une fiche.
4. Mettre en cache: une requête par utilisateur croisé, jamais une par message affiché.

---

## 7. On ne retrouve rien (ayoub)

On ne peut pas chercher dans les messages. Une fois qu'une information a défilé, elle est perdue: il faut se souvenir du salon et remonter à la main.

**Ce qui existe.** Le Hub a déjà une **recherche de conversations** (Cmd+K, `features/chat/search`): elle trouve une conversation par son nom ou ses participants, avec un index local en IndexedDB, reconstruit depuis le sync et effacé à la déconnexion. Mais elle ne lit pas le contenu des messages. Matrix a aussi une recherche côté serveur (`POST /_matrix/client/v3/search`), mais elle ne voit que ce que le serveur peut lire: elle marche sur le Hub d'aujourd'hui, en clair, et cessera de marcher dès que le chiffrement arrivera (#29). L'issue Hub #42 « Search entry point » est ouverte.

**Ce qu'on construit.** La recherche dans les messages, entièrement dans le navigateur, sur ce que l'utilisateur a déjà le droit de lire, en étendant l'index qui existe. Une barre de recherche façon Discord: filtrer par salon, par auteur, par date, et sauter directement au message dans son fil.

**Le piège.** Trois. L'index appartient à un appareil: sur un nouveau navigateur il est vide, il faut le reconstruire en repaginant l'historique. Il contient du texte en clair sur le poste, ce qui doit être assumé et effacé à la déconnexion, comme le Hub le fait déjà pour son index. Et Element résout ça côté bureau avec Seshat, un composant natif inutilisable dans un navigateur: on ne pourra pas le reprendre.

**La marche à suivre.**
1. Partir de `features/chat/search` (`coordinator.ts`, `storage.ts`) et de `MatrixConversationSearch.ts`: le stockage, le cycle de vie et l'effacement à la déconnexion sont déjà écrits.
2. Capter les messages **déjà déchiffrés** par le client à chaque synchronisation: corps, auteur, salon, horodatage, identifiant d'événement.
3. Les écrire dans l'index avec un index inversé. Une bibliothèque de recherche en pur JavaScript suffit; rien de natif, rien de serveur.
4. Reconstruire l'historique de façon **bornée**: `GET /rooms/{id}/messages?dir=b&limit=…`, N messages par salon et on s'arrête. Tout indexer au premier lancement ferait ramer le navigateur.
5. Chercher en local, puis sauter au message: `GET /_matrix/client/v3/rooms/{id}/context/{eventId}` rend les messages autour, de quoi ouvrir le fil au bon endroit.

---

## 8. Les documents vivent à côté des conversations (Charles)

On colle un lien, il remonte dans le fil et disparaît. Rien ne dit qu'un salon, un espace ou une réunion a des documents attachés.

**Ce qui existe.** La Suite Docs est en production: éditeur collaboratif temps réel, avec une gestion fine des droits. Et le précédent est déjà là: **Meet pousse les transcripts de réunion dans Docs et donne l'accès à qui le demande**, par son API server-to-server. Côté Hub, la feuille de route va vers Drive: pièces jointes (#28), outil Drive (#35), partage de fichiers Drive (#37), rien n'est fait. Côté Matrix, les événements d'état portent déjà ce genre de métadonnée attachée à un salon ou à un espace.

**Ce qu'on construit.** Un panneau « Documents » sur le salon, l'espace et le fil. Un événement d'état maison porte la liste des documents liés, Docs ou Drive; un fil n'ayant pas d'état propre, on l'accroche à son message racine. Ça se branche directement sur le chantier 2: l'ordre du jour et le compte rendu d'une réunion deviennent des documents liés au salon temporaire.

**Le piège.** Les droits ne suivent pas le lien. Docs a son propre contrôle d'accès: coller l'adresse d'un document dans un salon ne l'ouvre à personne, et les membres tomberont sur un refus. Il faut passer par l'API server-to-server pour accorder l'accès au moment où on lie le document, c'est exactement ce que fait Meet, donc le chemin est tracé.

**La marche à suivre.**
1. Lier: `PUT /rooms/{id}/state/fr.gouv.hub.documents/` avec la liste (adresse, titre, qui l'a ajouté). Pour un fil, prendre l'identifiant de son message racine comme clé d'état, puisqu'un fil n'a pas d'état propre.
2. Afficher: l'état arrive par le sync, le panneau ne coûte aucun appel supplémentaire.
3. Ouvrir les droits, l'étape qu'on ne peut pas sauter: lire les membres par `GET /rooms/{id}/joined_members`, puis les passer à l'API server-to-server de Docs, **depuis le back Django du Hub**, qui garde les identifiants, comme Meet le fait pour ses transcripts.
4. Créer un document depuis le Hub: appeler l'API de Docs, récupérer l'adresse rendue, l'écrire dans l'état du salon.
5. À confirmer avant de s'engager: la référence exacte de cette API. On sait qu'elle existe et ce qu'elle permet, on ne l'a pas encore lue.

---

## Répartition

À décider entre nous. Trois repères :

Les chantiers 1, 2, 5, 6 et 7, et la citation de message du 3bis, sont côté front, dans `src/frontend/apps/hub`: une méthode de plus dans `Driver.ts` et `MatrixDriver.ts`, un écran dans `features/chat`. Le 2 est le plus gros, le 1 sert d'habillage à tout le reste. Le 7 est le plus autonome: il part d'une recherche qui existe, ne dépend d'aucun autre chantier et ne touche pas au serveur.

Les chantiers 3, 3bis et 4 sont côté serveur: Application Service et module Synapse. Ils demandent du Python et une compréhension de Matrix, pas de front.

Le 8 est à cheval, comme la fonction du 6: le panneau côté front, l'appel à Docs ou à `people` depuis le back Django.
