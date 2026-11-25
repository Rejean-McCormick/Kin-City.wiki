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
