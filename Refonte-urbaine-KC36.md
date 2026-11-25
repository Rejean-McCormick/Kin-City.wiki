# Refonte urbaine KC36

La référence artistique est V30; le socle intégré est KC35. KC36 introduit des corrections structurelles et une cible de planification plus ambitieuse, sans retour aveugle au code V30.

## Alignement déjà présent dans les sources

| Élément | Correction |
|---|---|
| Fondations | Une par institution, surface à Y site + 0,32, distincte du gazon |
| Avenues | Dalle native seule autorité visible; pas de GLB de pavage superposé |
| EkoH | Six kiosques à deux poteaux et panneau double face, orientés par secteur |
| B10 | Huit plaques physiques d'accès; pas de BillboardGui dynamique dans cet adaptateur, pas de secteurs « 10 H » publics |
| B09 | `BranchRuntime` emploie `B10WayfindingKC36` |

Le rapport du 27 octobre documente 49 tests hors Studio réussis pour cet alignement. Il ne démontre pas que le scintillement du gazon ou toutes les collisions ont disparu en Play.

## Plan directeur restant à réaliser

Ordre cible : réserver voies et chemins, calculer parcelles et accès, valider emprises et niveaux, construire les fondations et façades, intégrer les intérieurs puis les signes et décors. Un compilateur de sites et un validateur spatial doivent rejeter les intersections et les surfaces concurrentes avant génération. Ce système général n'est pas implémenté par la seule présence de schémas et de documents.

Six intersections de projections route/bâtiment issues du plan KC35 restent documentées. La migration des emprises doit protéger les portes, ancres et retours et être approuvée B09/B10. Les 48 salles prévues et leurs volumes nécessitent également une revue de collision/accessibilité. La bibliothèque Art déco liée est préservée : 121 modèles source, dont 41 configurés dans le build KC33 et 80 en bibliothèque selon le registre historique. Ne pas confondre ces fichiers avec les 463 MeshParts relevés dans Studio.

Voir [Qualification](Qualification-et-depannage) pour les seuils de promotion et les mesures à produire.


**Sources dans le dépôt :** [docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md) · [docs/09-refonte-urbaine/01_VISION_ET_PLAN_DIRECTEUR.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/01_VISION_ET_PLAN_DIRECTEUR.md) · [docs/10-ai-coordination/01_SOURCE_OF_TRUTH.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/01_SOURCE_OF_TRUTH.md) · [docs/10-ai-coordination/11_KNOWN_ISSUES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/11_KNOWN_ISSUES.md).

## Les six intersections à examiner

L'audit statique KC35 calcule l'intersection entre une enveloppe de bâtiment orientée et une bande d'avenue. Il ne mesure pas une collision physique Roblox. Les chiffres historiques ci-dessous servent à prioriser une revue géométrique; ils ne sont pas un nouveau relevé de la Place actuelle.

| Bâtiment | Avenue | Surface commune estimée (studs²) |
|---|---|---:|
| Bibliothèque | KonnectED | 1181,4 |
| Hôtel de ville | Kreative | 1020,1 |
| Musée | Kreative | 785,0 |
| Campus | UCKK | 57,0 |
| Maison Orgo | ethiKos | 41,7 |
| Atelier Konstruct | keenKonnect | 3,5 |

La cible proposée réserve les voies, les parvis, les dégagements et les parcelles avant de placer les bâtiments. Une exception de superposition en projection doit correspondre à une infrastructure 3D documentée (pont, tunnel ou autre niveau) avec dégagement validé. Les nouvelles positions ne sont pas approuvées par cette page.

**Références techniques :** [docs/09-refonte-urbaine/02_CONTRAT_PARCELLAIRE_ET_VOIRIE.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/02_CONTRAT_PARCELLAIRE_ET_VOIRIE.md).
