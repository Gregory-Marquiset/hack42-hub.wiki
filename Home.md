# hack42-hub

Wiki de l'équipe hack42 pour le Challenge La Suite Numérique x 42 (Oléron,
14–18 septembre 2026) : matorgue, michen, aykrifa, lnunez, gmarquis, cdutel.

On part du Hub de La Suite, `suitenumerique/hub`. Le dépôt ne contient que son
code. Tout ce qui ne concerne que nous, documentation et déploiement, est ici
ou sur nos serveurs.

**Les branches du hackathon partent directement du `main` du fork**, et y
reviennent par PR.

## Où en est-on (17 septembre)

| | Adresse | Version |
|---|---|---|
| **prod** | https://hack42-hub.duckdns.org | **v0.6.0** |
| **staging** | https://hack42-staging.duckdns.org | `main`, en avance sur la prod |

Autour du Hub, sur nos serveurs : Keycloak commun, Docs, Meet, People et Mon
compte (voir [[Developper]]), les bots de démonstration, et le GPU qui fait
tourner les bots et les sous-titres des réunions.

**Dans la prod (v0.6.0)** :

- recherche des conversations et des messages, historique compris ;
- Ariane, l'assistant (`@Ariane`), dans les salons et dans le chat des appels ;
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

**Le staging** est en avance sur la prod dès qu'une PR est fusionnée : c'est là
qu'on essaie avant de poser un tag.

## Les pages

- [[Objectifs]] — ce qu'on veut construire pendant le challenge
- [[Tester]] — les adresses et les comptes de démonstration, pour essayer le Hub
- [[Developper]] — brancher son Hub sur Docs, Meet et le Keycloak commun, et
  travailler sur les réunions
- [[Deploiement]] — staging, prod et la Suite : publier, suivre, dépanner
