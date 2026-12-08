# Coordination des dix chantiers

| Branche | Place logique | Responsabilité |
|---|---|---|
| B01 | `city_hall` | Accueil / Hôtel de ville |
| B02 | `ekoh_tower` | Observatoire EkoH |
| B03 | `library` | Grande Bibliothèque |
| B04 | `campus` | Université King Klown |
| B05 | `justice_palace` | Agora Korum |
| B06 | `innovation_lab` | Atelier Konstruct |
| B07 | `museum` | Galerie Konservation (entrée verrouillée) |
| B08 | `orgo_center` | Maison Orgo |
| B09 | Aucune | Contrats, intégration, qualification et migrations |
| B10 | `city` | Ville, extérieurs, voirie et signalétique |

B01–B08 possèdent les aménagements locaux; B10 possède le domaine extérieur; B09 arbitre les changements partagés et la cohérence des identifiants. Les dix chantiers ne sont pas dix Places publiées ni nécessairement dix branches Git distantes. Les contributions se trouvent dans `contrib/places/`, les contrats et instructions dans `docs/B09/` et `docs/10-ai-coordination/`.

## Flux de travail

Lire `AGENTS.md` et le brief de responsabilité avant de modifier les modules. Conserver les 23 fichiers de contrat gelés sauf migration autorisée. Une modification de parcelle, porte ou ancre passe par B09 et B10; aucune contribution locale ne doit déplacer silencieusement les repères communs. Chaque remise documente la révision de base, les fichiers modifiés, les tests effectués, les impacts, les risques et le retour arrière. Les statuts Ready du constructeur ne sont pas une acceptation de livraison.

B07 conserve la fermeture serveur de l'entrée musée; B08 emploie le module natif KC33 plutôt que le vieux preview V3; B10 utilise l'adaptateur de signalétique KC36. L'intégration urbaine complète reste à concevoir et qualifier.


**Sources dans le dépôt :** [AGENTS.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/AGENTS.md) · [docs/10-ai-coordination/02_BRANCH_MATRIX.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/02_BRANCH_MATRIX.md) · [docs/B09/README_B09.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/B09/README_B09.md) · [src/server/BranchRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/BranchRuntime.luau).

## Livrer une contribution vérifiable

Une contribution doit identifier son périmètre, sa référence de départ, les fichiers modifiés et les contrats préservés. Les changements communs passent par B09; les effets sur la voirie et les façades sont revus avec B10. Les aperçus autonomes historiques ne doivent pas écraser le runtime intégré. Les sources déclaratives et leur projection générée doivent rester cohérentes. Le dossier de qualification doit décrire les tests effectués, leurs limites et les conditions de retour arrière.

**Références techniques :** [docs/10-ai-coordination/09_INTEGRATION_PROTOCOL.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/09_INTEGRATION_PROTOCOL.md).

## Référence propriétaire — snapshot du 7 décembre 2026

Protocole de coordination, non preuve d'une intégration complète.

### Branch lifecycle

`DRAFT → READY_FOR_REVIEW → CONTRACT_CHECK → SPATIAL_REVIEW → MERGE_CANDIDATE → STAGING_QA → ACCEPTED`.

A branch can be **source-merged and runtime-wired** while still `BLOCKED` for visual or published-client acceptance. The KC35 branch ledger intentionally records `runtime_integrated=true` and `studio_validated=false` together.

### Scope conflict rules

- B01–B08 may add building-internal décor only unless explicitly approved via a shared surface/interface RFC.
- B10 may propose building plots but may not rename institutional room/door contracts.
- B09 may adapt runtime but must not erase a branch's approved artistic intention silently.
- Asset master edits occur via separate package publication workflow and are **not** part of ordinary branch handoffs.

Source du dépôt : `docs/10-ai-coordination/09_INTEGRATION_PROTOCOL.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
