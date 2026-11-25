# Conception ludopédagogique

**Orientation de développement**, non fonctionnalité scolaire déjà déployée. Kin City vise à rendre les connaissances et la collaboration accessibles dans un monde à explorer. Il ne s'agit pas de convertir chaque lieu en questionnaire ni d'imposer à chaque visiteur le statut d'apprenant.

## Trois couches à distinguer

| Couche | Fonction |
|---|---|
| Monde | Lieux, déplacements, objets, ambiance et personnages |
| Structure de jeu | Règles, rôles, progression, interactions et retour |
| Contenu pédagogique | Situation-problème, notion, objectif, indices, critères et preuves |

Une coquille générique de jeux éducatifs pourrait réutiliser la structure de jeu pour plusieurs contenus, sans recopier les moteurs pédagogiques ou opérationnels externes. Le jeu local reste indépendant lorsque ces services ne sont pas disponibles.

## Concevoir l'interdépendance

La coopération n'est pas uniquement le fait d'être simultanément présent. Un défi peut répartir des informations complémentaires entre rôles : un joueur connaît une quantité nécessaire, un autre les ressources disponibles. Ils doivent se communiquer ces informations, choisir une stratégie et expliquer leur solution. Cette organisation rend la coopération pertinente pour le problème plutôt que simplement obligatoire.

Exemple de conception : dans La fête de la sorcière, une équipe doit préparer six invitations, avec deux invitations par feuille et deux feuilles disponibles. La résolution détermine que trois feuilles sont nécessaires et qu'il en manque une. Le contenu mathématique reprend une activité locale Ekole-Quebec; l'attribution des informations à des rôles et la mise en scène Roblox restent à concevoir et à éprouver. Aucun résultat d'élève réel n'est utilisé ici.

## Cycle d'une mission proposée

1. Présenter le contexte, le but et les moyens disponibles.
2. Distribuer des rôles accessibles et des informations pertinentes.
3. Permettre l'exploration et l'expérimentation dans un espace autorisé.
4. Recueillir les solutions et les justifications; permettre les essais et la correction.
5. Donner une rétroaction locale lisible, puis organiser une réflexion individuelle ou collective.
6. Si une intégration autorisée existe, transmettre uniquement les preuves prévues par le contrat pédagogique.

## Surface de préparation et surface de jeu

La préparation d'une mission pourrait s'appuyer sur les scénarios Kontexte, les contenus Ekole et les rôles préparés dans Kompose. Akor fournit des mécanismes de revue et de prévalidation. L'exécution de tâches autorisées appartient à Orgo, tandis que Kin City présente la situation et les interactions. Les packs de revue existants ne constituent pas une permission de mise en production. Les configurations de mission doivent rester distinctes des données sensibles des participants.

## Critères d'évaluation proposés

| Dimension | Observations possibles |
|---|---|
| Compréhension | Le joueur identifie le problème et peut expliquer la solution |
| Coopération | Les contributions sont complémentaires, sans exclusion systématique |
| Expérience de jeu | Le défi, les indications et la rétroaction sont compréhensibles |
| Accessibilité | Plusieurs modes de commande, une reprise après absence et un rythme adapté |
| Validité pédagogique | L'enseignant peut examiner une preuve liée à un objectif explicite |

Ces critères constituent un cadre de conception, pas des résultats scientifiques. Les essais de jeu et la validation pédagogique doivent être documentés séparément. Voir [Missions éducatives](Missions-educatives), [Intégration kOA](Integration-kOA) et [Sécurité et accessibilité](Securite-et-accessibilite).


**Références techniques :** [docs/00-fondations/perimetre.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/00-fondations/perimetre.md) · [config/library_journey.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/library_journey.json) · [src/server/CooperativeRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/CooperativeRuntime.luau).
