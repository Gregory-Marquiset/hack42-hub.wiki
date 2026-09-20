# Tester le Hub

Les mêmes comptes de démonstration partout : les trois Hub, Docs et Meet.

| | Adresse | Ce qui y tourne |
|---|---|---|
| **Vitrine** | https://hack42-le-hub.duckdns.org | la présentation du projet |
| **Hub du hackathon** | https://hub.hack42-le-hub.duckdns.org | la version présentée au jury, avec ses espaces, documents et réunions de démo |
| **Hub prod** | https://gmarquis-hub-prod.duckdns.org | la dernière version publiée, vide |
| **Hub staging** | https://gmarquis-hub-staging.duckdns.org | le travail en cours de l'équipe, vide, peut casser |
| **Docs** | https://docs.gmarquis-hub-suite.duckdns.org | l'éditeur de documents de La Suite |
| **Meet** | https://meet.gmarquis-hub-suite.duckdns.org | la visio de La Suite |

## Les comptes de démonstration

| Identifiant | Mot de passe |
|---|---|
| `demo0` à `demo9` | `Hack42Demo2026` |

Ouvrir l'adresse, cliquer sur le bouton de connexion, puis saisir l'identifiant
et le mot de passe sur la page « La Suite hack42 ».

Ces comptes sont **partagés** entre tous les testeurs :

- leur mot de passe ne peut pas être changé ;
- ne publiez rien de personnel ni de sensible, tout le monde peut lire ce que vous écrivez ;
- tout peut être effacé à tout moment ;
- après dix mots de passe faux, le compte est bloqué un quart d'heure.

Si un compte ne répond plus, essayez-en un autre et prévenez l'équipe.

## Ce qu'on peut essayer

À la première connexion, une **visite guidée** présente ce que le Hub sait
faire ; elle reste dans le menu de votre compte (**Découvrir le Hub**).

Les trois Hub ont été remis à neuf les 19 et 20 septembre, avec le même
contenu : l'espace **Pôle logiciels — DINUM** et ses dix salons, animés par
**vingt agents publics fictifs** (des bots, avec des noms, des postes et des administrations
inventés, qui écrivent un message toutes les cinq minutes). Six salons portent
déjà des documents et des réunions passées, dont on peut télécharger
l'archive ; les quatre autres se remplissent au fil de l'eau.

- **La recherche** : Cmd+K ou Ctrl+K pour retrouver une conversation ou un message, anciens messages compris. Un résultat ouvre le message à sa place dans la conversation, ou dans son fil quand c'est une réponse.
- **Les notifications** : réglez qui vous notifie, où et comment, depuis les réglages ; une conversation se met en sourdine depuis son menu.
- **Ariane, l'assistante** : écrivez `@Ariane` suivi de votre question dans un salon. `@Ariane /aide` liste ses commandes (`/juriste`, `/avocat`, `/po`, `/pm`).
- **Espaces et salons** : créez-en depuis le panneau de gauche, avec le « + ».
- **Les documents d'un salon** : l'onglet **Documents** liste les fichiers
  partagés dans le salon ; le « + » en ajoute depuis votre appareil. Dans un
  salon chiffré, ils sont chiffrés par votre navigateur avant l'envoi.
- **La présence** : un point de couleur montre qui est en ligne ; changez votre disponibilité depuis le menu de votre compte.
- **Docs et Meet** : même compte, rien à recréer.

### Une réunion de bout en bout

Pour jouer à plusieurs, ouvrez un deuxième compte de démonstration dans une
fenêtre de navigation privée.

1. Dans une conversation, cliquez sur l'icône caméra, puis **Nouvelle réunion** :
   donnez un nom, une durée, un ordre du jour, joignez un fichier `.txt` ou `.md`,
   puis **Appel immédiat** (ou **Programmer** pour plus tard).
2. L'appel s'ouvre dans le Hub. Réduisez la fenêtre pour continuer à discuter ;
   l'organisateur voit le temps écoulé, peut renommer la réunion, la prolonger
   de 15 minutes ou la clôturer.
3. Dans l'appel, le bouton **CC** affiche les **sous-titres** en direct. Dans le
   chat de l'appel, écrivez `@Ariane résume` : elle répond à partir de ce qui a
   été dit et écrit depuis votre arrivée.
   Le bouton **tableau blanc** ouvre un Excalidraw à côté de l'appel, **pour
   tous les participants à la fois** : vous dessinez sur le même tableau,
   chacun sous son nom, et il est vierge à chaque nouvelle réunion.
   Le bouton **inviter** affiche le lien de l'appel, à donner à quelqu'un qui
   n'est pas dans le salon ; il s'affiche déjà à la création d'un appel.
4. **Clôturez** : la fenêtre se ferme chez tout le monde, et la **transcription**
   arrive dans les documents de la réunion (un document Docs).
5. Dans le panneau des réunions, **Historique** : téléchargez l'**archive** de la
   réunion (ordre du jour, participants, documents, transcription, chat, et le
   tableau blanc en `.excalidraw`). Son nom porte la réunion, le salon, le jour
   et l'heure. Le tableau est relu une quinzaine de secondes après la clôture :
   laissez passer une demi-minute avant de télécharger.
6. Une réunion dont l'heure de fin est passée **se clôture toute seule** dès que
   plus personne n'est dans l'appel.

### Une réunion programmée

1. **Nouvelle réunion**, choisissez une date et une heure, puis **Programmer** :
   vous arrivez sur sa fiche, avec son lien d'invitation.
2. **Ariane vous écrit en privé** — à vous et à chaque membre du salon — quand la
   réunion est programmée, quand elle démarre et quand elle se clôture. Son
   message nomme le salon et son espace ; celui du démarrage porte un bouton
   **Rejoindre la réunion**, qui ouvre l'appel sans quitter la page.
3. Sur sa fiche, le « + » **ajoute des documents** depuis votre appareil (20 Mo
   au plus par fichier) : n'importe quel membre peut en ajouter tant que la
   réunion n'est pas clôturée, et ils partent dans l'archive. **Docs** ajoute le
   lien d'un document existant, et **Nouveau document Docs** en crée un vide à
   votre nom — pensez ensuite à le partager dans Docs, sinon les autres ne
   l'ouvriront pas.
4. Un quart d'heure avant l'heure, **l'icône des réunions** du salon porte une
   pastille ; elle devient verte quand la réunion est en cours.

**Autres nouveautés** :

- **Le chiffrement de bout en bout** : un message privé est toujours chiffré ; un
  salon l'est si vous le choisissez à sa création (ce choix est définitif). Un
  cadenas le signale.
- **Les étiquettes de métier** (PO, PM, DEV ou un titre libre), à régler dans
  **Mon rôle**, dans le menu de votre compte, et affichées à côté des noms.

## À savoir

- Le Hub est un logiciel en développement : il n'est pas prêt pour la production, et ce n'est pas un service de l'État.
- Les conversations peuvent être **chiffrées de bout en bout** : c'est toujours le cas d'un message privé, et au choix pour un salon, à sa création.
- **Les documents d'une réunion** (fichiers joints à sa fiche) et **son ordre du jour** sont gardés en clair par le Hub, même dans un salon chiffré : ils servent à l'archive. Les documents d'un **salon** chiffré, eux, restent chiffrés.
- **Le tableau blanc** est un Excalidraw hébergé sur nos machines ; qui a le lien de l'appel peut ouvrir le tableau de la réunion. Les dessins sont enregistrés chiffrés chez Excalidraw, le temps de la collaboration.
- **Ariane** répond grâce à **Albert**, l'API d'IA de l'État, hors de nos machines : la question et le contexte qu'elle lit y sont envoyés. Elle ne lit que ce que vous avez le droit de lire, et rien d'un salon chiffré. Ses réponses peuvent être fausses. Sa clé d'accès a été prêtée pour le hackathon : quand elle expire, Ariane continue d'annoncer les réunions mais ne répond plus aux questions.
- **Les sous-titres** sont calculés sur nos machines. La transcription d'une réunion est enregistrée dans Docs, au nom de son organisateur : avec un compte partagé, tous ceux qui l'utilisent peuvent la lire.
- **Les appels Meet sont ouverts à qui a le lien.**
