# Catalogues et contrats

## Référence des contrats

[Contrats présents dans le snapshot](Snapshot-Contract-Reference). Contrats du dépôt ; aucune preuve de publication Roblox.

**Sources du snapshot :** `schemas/city.schema.json`, `schemas/place_recipe.schema.json`, `schemas/spatial.schema.json`, `schemas/doors.schema.json`.


## Registres principaux

| Fichier | Objet |
|---|---|
| [city.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/city.json) | Plan de ville |
| [districts.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/districts.json) | Secteurs et ancrages |
| [buildings.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/buildings.json) | Identités des institutions |
| [places.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/places.json) | Lieux logiques et ancrages |
| [doors.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/doors.json) | Entrées, sorties et routage |
| [spatial.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/spatial.json) | Géométrie et coordonnées locales en studs |
| [interactions.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/interactions.json) | Objets interactifs |
| [capabilities.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/capabilities.json) | Capacités futures et propriétaires |
| [assets.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/assets.json) | Références d'assets |
| [messages.fr.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/messages.fr.json) | Messages localisés |

Les identifiants permanents ne doivent pas être réutilisés pour une autre entité. Les libellés localisés ne sont pas les clés d'identité. Les versions, semences, géométries et références doivent permettre de reproduire un build donné. Une destination logique peut correspondre à un intérieur local; elle ne prouve pas l'existence d'une Place publiée.

## Contrats d'interaction

- La porte est une action de navigation avec destination autorisée et retour.
- Le prompt métier `stub` rend `COMING_SOON`, sans opération réelle.
- Une interaction locale réussie peut rendre `LOCAL_SUCCESS` dans son contexte.
- Le client ne choisit pas librement la capacité sensible : contrôle serveur, validation de proximité et limitation du rythme.

Modifier les manifestes et configurations sources plutôt que les fichiers générés à la main. Valider la cohérence des références, puis régénérer les artefacts nécessaires. L'architecture cible historique des catalogues est conservée; comparer avec les modules effectivement appelés par la livraison actuelle.

Sources : [docs/03-contrats/manifestes.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/03-contrats/manifestes.md) · [docs/03-contrats/interactions.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/03-contrats/interactions.md) · [docs/03-contrats/portes.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/03-contrats/portes.md) · [src/server/PromptRouter.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/PromptRouter.luau).

## Invariants B09

La référence KC33 verrouille 23 fichiers de contrat. Les neuf clés de Place, les 16 enregistrements de portes réciproques et les 49 ancres restent stables; 24 salles compilées et 24 salles supplémentaires sont prévues. La fermeture B07 est une exception explicite à la disponibilité des entrées. Tout changement de contrat nécessite une migration approuvée par B09, pas un renommage local. Le schéma de parcelles KC36 et les gates de planification sont des spécifications; ils ne prouvent pas l'existence d'un compilateur urbain complet.


**Sources dans le dépôt :** [docs/10-ai-coordination/01_SOURCE_OF_TRUTH.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/01_SOURCE_OF_TRUTH.md) · [docs/10-ai-coordination/10_QUALITY_GATES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/10_QUALITY_GATES.md) · [docs/09-refonte-urbaine/contrats/site_manifest.schema.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/contrats/site_manifest.schema.json).

## Exemple de lecture des identifiants

`konnected.library` désigne un bâtiment, `library` une destination logique et `city.konnected.library.entry` sa porte depuis la ville. Le libellé public peut évoluer sans changer ces identifiants. Une modification de géométrie doit conserver les relations de navigation ou faire l'objet d'une migration documentée. Un registre d'assets associe les ressources à leur usage et leur provenance; son existence ne prouve pas que le moteur a chargé les ressources.
