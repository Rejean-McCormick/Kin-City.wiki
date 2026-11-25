# Missions éducatives et jeu coopératif

**Chantier proposé, non connecté.** Kin City donne un contexte spatial aux activités d'apprentissage; une coquille générique pourrait réutiliser une structure de mission en changeant le contenu, les rôles et les objectifs. Les visiteurs conserveraient la liberté de jouer sans parcours scolaire imposé.

## Socle disponible et pistes

Le code de la Grande Bibliothèque contient « Le livre sans dernière page », avec trois fragments et un retour à la station d'accueil. Des mécanismes coopératifs existent aussi comme modules locaux, dont l'activation courante doit être vérifiée. Ils ne démontrent pas encore une mission coopérative complète en classe.

La coquille proposée sépare la situation-problème, les informations et ressources distribuées, les actions de joueurs, les règles de progression, la rétroaction et les éléments de preuve. Un enseignant pourrait adapter un scénario sans modifier le code du monde à chaque activité. La réussite ludique ne se confond pas avec une maîtrise disciplinaire.

## Architecture cible

Kontexte (scénarios), Ekole (objectifs et preuves), Kompose (préparation), Akor (prévalidation), Orgo (exécution autorisée), Konnaxion (collaboration), Karacter (personnages) et les mécanismes d'interopérabilité ont des responsabilités propres. Kin City projette les activités dans le monde Roblox; les autorités métier restent externes. Voir [Intégration kOA](Integration-kOA).

La fête de la sorcière et Le mystère de la bibliothèque sont des candidats à une adaptation de scénarios; ils ne sont pas annoncés comme jeux Roblox disponibles. L'interdépendance de rôles et le partage d'informations doivent être validés pédagogiquement, avec rétroaction individuelle et collective, inclusion des participants et supervision adaptée.

## Conditions avant usage scolaire

Concevoir une maquette de mission, vérifier les règles sur données synthétiques, éprouver la navigation et les interactions multijoueurs, prévoir les solutions de reprise et les contraintes de confidentialité. Ne pas transmettre de données d'élèves ni déclencher des tâches réelles sans autorisation et qualification de bout en bout. Aucune promesse d'efficacité pédagogique, de certification ou d'adoption institutionnelle n'est établie.

Le travail universitaire de conception reste distinct du dépôt produit et du wiki public; les consignes et productions académiques ne sont pas publiées ici.


**Sources dans le dépôt :** [config/library_journey.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/library_journey.json) · [src/server/LibraryJourneyRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/LibraryJourneyRuntime.luau) · [src/server/CooperativeRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/CooperativeRuntime.luau) · [src/server/init.server.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/init.server.luau) · [catalog/capabilities.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/capabilities.json).

## Un format réutilisable plutôt qu'un jeu par notion

Le devis cible pourrait associer un identifiant de mission, une révision, des rôles, des stations, des informations distribuées, des règles de transition, des retours et des références d'objectifs pédagogiques. Ces champs constituent une proposition de conception, pas un nouveau schéma canonique. La fête de la sorcière est un bon scénario candidat pour les mathématiques et la coordination; le mystère de la bibliothèque pour la compréhension et la recherche d'indices. Leur généralisation devra être éprouvée sans modifier les règles du monde à chaque scénario. Voir [Conception ludopédagogique](Conception-ludopedagogique).
