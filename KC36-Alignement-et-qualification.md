# KC36 Alignement et qualification

**État du snapshot au 7 décembre 2026.** KC36 ALIGNEMENT-1 est la référence de migration du 27 octobre ; le dépôt source ne contient pas la Place Roblox active ni une preuve de publication.

## Deux états à séparer
Le paquet complet historique KC36 contient le socle Luau KC35, dix branches B01–B10, 121 GLB sources et l’intégration B09. La mise à jour ALIGNEMENT-1 ajoute une correction structurelle et le script Studio `studio/KC36_INSTALL_ALIGNEMENT_COMMAND_BAR.luau`. Ne pas appliquer l’ancien installateur v31.9.7 à la Place active.

## Intervention Studio
Le fichier `.rbxl` reste séparé. Arrêter Play, enregistrer une copie de la Place avant alignement, et suivre `MISE_A_JOUR_KC36_LIRE_EN_PREMIER.md` sur la copie. Préserver les IDs des portes et ancres, le PackageLink protégé Art Deco et le verrou du musée B07. L’extraction d’un ZIP source ne reconstruit pas le Package Roblox.

## Qualification
Les vérifications de consolidation Python ne prouvent ni le rendu Play-mode, ni la mobilité/streaming, ni la téléportation, ni une publication multi-Place. La référence visuelle V30 reste distincte de l’état opérationnel. Les 121 modèles GLB sont des sauvegardes source, pas les 463 MeshParts enregistrées dans le Package Studio.

## Sources du dépôt

- `MISE_A_JOUR_KC36_LIRE_EN_PREMIER.md`
- `START_HERE_KC36.md`
- `VALIDATION_KC36_REPO.md`
- `docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md`

Les résultats rapportés proviennent de ces sources ; aucune campagne applicative n’a été réexécutée lors de cette mise à jour du wiki.
