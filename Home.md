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
| **prod** | https://hack42-hub.duckdns.org | **v0.3.0** |
| **staging** | https://hack42-staging.duckdns.org | `main`, en avance sur la prod |

Autour du Hub, sur nos serveurs : Keycloak commun, Docs, Meet, People et Mon
compte (voir [[Developper]]), les bots de démonstration, et le GPU qui fait
tourner les bots et les sous-titres des réunions.

**Dans la prod (v0.3.0)** :

- recherche des conversations et des messages, historique compris ;
- Ariane, l'assistant (`@Ariane`), dans les salons et dans le chat des appels ;
- espaces et salons créés depuis le panneau de gauche, photos de profil ;
- présence en temps réel et disponibilité ;
- réunions depuis une conversation : fenêtre d'appel dans le Hub, réductible,
  nom, durée, programmation, prolongation et clôture par l'organisateur ;
- sous-titres en direct, transcription enregistrée dans Docs à la clôture,
  clôture automatique d'une réunion terminée et vide, archive téléchargeable par
  les membres (ordre du jour, participants, documents, transcription, chat).

**En plus sur le staging**, pas encore publié : chiffrement de bout en bout des
conversations (#39), étiquettes de métier facultatives sur les profils (#45).

## Les pages

- [[Objectifs]] — ce qu'on veut construire pendant le challenge
- [[Tester]] — les adresses et les comptes de démonstration, pour essayer le Hub
- [[Developper]] — brancher son Hub sur Docs, Meet et le Keycloak commun, et
  travailler sur les réunions
- [[Deploiement]] — staging, prod et la Suite : publier, suivre, dépanner
