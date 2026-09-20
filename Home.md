# hack42-hub

Wiki de l'équipe hack42 : matorgue, michen, aykrifa, lnunez, gmarquis, cdutel.
**Lauréate du Challenge La Suite Numérique x 42** (Oléron, 14–18 septembre 2026).

On part du Hub de La Suite, `suitenumerique/hub`. Le dépôt ne contient que son
code. Tout ce qui ne concerne que nous, documentation et déploiement, est ici
ou sur nos serveurs.

**Les branches partent du `main` du fork**, et y reviennent par PR.

## Les environnements (depuis le 19 septembre)

| | Adresse | Version |
|---|---|---|
| **vitrine** | https://hack42-le-hub.duckdns.org | présentation du projet, lien vers la démo |
| **hackathon** | https://hub.hack42-le-hub.duckdns.org | la version présentée au jury (branche `hackathon`) |
| **staging** | https://gmarquis-hub-staging.duckdns.org | `main`, le travail en cours |
| **prod** | https://gmarquis-hub-prod.duckdns.org | le dernier tag `v*` |

Les trois portent le même monde : un espace, dix salons, vingt bots au nom
français, et des documents et réunions passées dans six salons.

Autour des Hub, sur nos serveurs : la Suite (Keycloak commun, Docs, Meet et
LiveKit, sur https://gmarquis-hub-suite.duckdns.org), et le GPU qui calcule les
sous-titres des réunions. Les bots écrivent un message toutes les cinq minutes
sur chaque Hub.

**Dans la version du hackathon** :

- recherche des conversations et des messages, historique compris ;
- Ariane, l'assistante (`@Ariane`), dans les salons et dans le chat des appels ;
- espaces et salons créés depuis le panneau de gauche, photos de profil ;
- présence en temps réel et disponibilité ;
- réunions depuis une conversation : fenêtre d'appel dans le Hub, réductible,
  nom, durée, programmation, prolongation et clôture par l'organisateur ;
- sous-titres en direct, transcription enregistrée dans Docs à la clôture,
  clôture automatique d'une réunion terminée et vide, archive téléchargeable par
  les membres (ordre du jour, participants, documents, transcription, chat) ;
- tableau blanc partagé à côté de l'appel : il s'ouvre pour tous les
  participants à la fois, chacun y dessine sous son nom, il repart vierge à
  chaque réunion et se retrouve dans l'archive ;
- Ariane prévient chaque membre en message privé quand une réunion est
  programmée, démarre et se clôture — avec le salon, son espace, et un bouton
  qui ouvre l'appel dans le Hub ; l'icône des réunions signale une réunion
  imminente ou en cours ;
- lien d'invitation d'un appel, pour des personnes extérieures au salon ;
- fiche d'une réunion à venir : ordre du jour, documents, ajout de fichiers ;
- documents d'un salon, partagés depuis l'appareil, chiffrés dans le navigateur
  quand le salon l'est ;
- adresses web cliquables dans les messages ;
- réglages des notifications Matrix depuis le Hub, et mise en sourdine d'une
  conversation ;
- documents Docs d'une réunion : tout membre en liste un ou en crée un vide ;
- panneau de gauche remanié : les espaces sur un rail, avec leurs icônes, et
  trois listes fixes (espaces, messages directs, salons) ;
- chiffrement de bout en bout des conversations, étiquettes de métier
  facultatives sur les profils.

## Les pages

- [[Objectifs]] — ce qu'on voulait construire pendant le challenge, et où on en est
- [[Tester]] — les adresses et les comptes de démonstration, pour essayer le Hub
- [[Developper]] — brancher son Hub sur Docs, Meet et le Keycloak commun, et
  travailler sur les réunions
- [[Deploiement]] — les trois environnements et la Suite : publier, suivre, dépanner
