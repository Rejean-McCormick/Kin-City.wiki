# Architecture technique

> **Actualisation — 7 décembre 2026:** KC36 ALIGNEMENT-1 est la référence de migration du 27 octobre ; le dépôt source ne contient pas la Place Roblox active ni une preuve de publication. Voir [KC36 Alignement et qualification](KC36-Alignement-et-qualification). Les éléments datés ci-dessous restent des références historiques dans leur périmètre.

La génération de la ville et le runtime sont séparés des applications métier kOA. Les sources Luau sont organisées en modules partagés, serveur et client; les manifestes déterminent la géométrie, les lieux, les portes, les interactions et les ressources.

```mermaid
flowchart TD
  A[Catalogues et configuration] --> B[Validation et compilation]
  B --> C[Modules partages et plan]
  C --> D[Installateur Roblox Studio]
  D --> E[WorldBuilder et runtime serveur]
  E --> F[Ville et interieurs locaux]
  F --> G[Prompts et UI client]
  E --> H[Reponses locales ou stubs]
```

## Organisation du dépôt

| Répertoire | Rôle |
|---|---|
| `catalog/`, `config/`, `schemas/` | Données, options, contrats |
| `src/shared/` | Plan, messages, routing et configurations partagés |
| `src/server/` | Construction, contrôle des interactions et services locaux |
| `src/client/` | HUD, navigation, caméra, menu, lecteur et affichage |
| `assets/` | Ressources sources et références |
| `tools/`, `tests/` | Génération et vérifications statiques |
| `build/`, `installer/` | Artefacts nécessaires à l'installation |
| `contrib/places/` | Contributions des neuf lieux logiques |
| `studio/`, `tools/studio/` | Migrations ciblées et audits Studio |
| `docs/` | Documentation, décisions et qualification |

## Cycle d'exécution

[Initialisation serveur](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/init.server.luau) appelle WorldBuilder, configure PlayerTravel et PromptRouter, puis active les services locaux retenus. [Initialisation client](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/client/init.client.luau) démarre le menu et la musique indépendamment des autres interfaces, puis initialise les HUD et outils. Les sources historiques ne sont pas toutes démarrées. Le serveur garde l'autorité sur les actions et les réponses.

`LOCAL_UNIVERSE` est la configuration courante. L'architecture prévoit `MULTI_PLACE`, mais les IDs de publication individuels sont à `null`; ne pas présenter ce mode comme qualifié. Les métadonnées de build historiques peuvent conserver des numéros antérieurs : la référence de ce wiki est le snapshot KC36 et ses sources effectives. Les README historiques ne suffisent pas à établir le dernier état.

Sources : [config/runtime.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/runtime.json) · [config/place_ids.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/place_ids.json) · [docs/02-architecture/ensemble.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/02-architecture/ensemble.md) · [docs/07-construction/README.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/07-construction/README.md).

## Intégration des contributions

Après `WorldBuilder.build(true)`, `BranchRuntime.apply` raccorde les contributions des institutions et de la ville. B09 contrôle les contrats communs; B10 possède les extérieurs. Le générateur urbain général KC36 reste une cible de conception, distincte des corrections déjà présentes. Voir [Coordination B01–B10](Coordination-B01-B10) et [Refonte urbaine KC36](Refonte-urbaine-KC36).


**Sources dans le dépôt :** [src/server/BranchRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/BranchRuntime.luau) · [docs/10-ai-coordination/02_BRANCH_MATRIX.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/02_BRANCH_MATRIX.md) · [docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md).

## Délimiter les quatre niveaux d'état

Les données de conception dans les catalogues décrivent le monde reproductible. Les modules générés en sont une projection. Les instances Roblox et les journaux d'édition sont des états d'exécution ou de travail distincts. Enfin, les données métier kOA demeurent sous contrôle des applications propriétaires. Une retouche locale ne modifie pas automatiquement le catalogue; une réponse de jeu ne devient pas une écriture métier.

```mermaid
flowchart LR
 A[Manifestes versionnes] --> B[Generation]
 B --> C[Instances Roblox]
 D[Retouches autorisees] --> C
 D -. revue et promotion .-> A
 C -. futur contrat autorise .-> E[Services proprietaires]
```

Voir [Catalogues et contrats](Catalogues-et-contrats), [Atelier du monde](Atelier-du-monde) et [Intégration kOA](Integration-kOA).
