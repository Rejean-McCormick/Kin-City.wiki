# Univers et identité artistique

## La ville comme langage

Kin City traduit une architecture abstraite en lieux. Une bibliothèque évoque la transmission du savoir; un atelier, l'expérimentation; une agora, la confrontation des perspectives; un musée, la mémoire collective. Cette correspondance donne aux visiteurs une manière spatiale de comprendre des fonctions qui seraient autrement présentées dans des menus.

Le document fondateur *Kin City : une interface virtuelle visionnaire pour l’initiative kOA* associe la ville à l'île René-Levasseur, au réservoir Manicouagan et au mandala. Le cercle et les liaisons radiales représentent des activités interdépendantes, non une hiérarchie de valeur entre les personnes. Le nombre π participe à cette lecture symbolique. Une tour du savoir inspirée du mont Babel demeure une idée de la vision fondatrice, pas un nouvel asset déclaré disponible.

## Une identité reconnaissable à plusieurs échelles

| Échelle | Intention de conception |
|---|---|
| Silhouette | Reconnaître la cité et ses grands repères avant de lire des panneaux |
| Quartier | Identifier une ambiance et une vocation par les formes, les couleurs et les activités |
| Façade | Comprendre la fonction du bâtiment et trouver une entrée |
| Intérieur | Découvrir progressivement les salles, le mobilier et les points d'intérêt |
| Objet | Donner une réponse lisible à une action, sans surcharge d'interface |

Les choix architecturaux doivent soutenir la navigation plutôt que la masquer. Le style ne justifie pas un obstacle, un texte illisible ou une surface superposée qui scintille. Les repères physiques, l'éclairage et les vues longues doivent fonctionner ensemble.

## Art déco, matières et ambiance

La base KC36 conserve les ressources Art déco, les catalogues de contextes et de placements, les matériaux historiques, la musique et les ambiances. Les modèles peuvent être mutualisés et réutilisés; la présence d'un fichier source ne prouve ni son import dans Studio, ni sa visibilité dans le client publié.

Le registre historique distingue 121 modèles (41 associés au build KC33, 80 en bibliothèque) et un relevé Studio de 463 MeshParts. Ce sont des unités différentes. La référence visuelle V30 reste une orientation de qualité : il s'agit de retrouver des choix heureux de composition, pas de restaurer indistinctement un ancien runtime.

## Personnages et récit

Les habitants, les guides, les lieux de rencontre et King Klown contribuent à l'atmosphère. Le récit du Livre sans dernière page met en relation trois gestes : observer, relier et imaginer. Cette narration constitue un point de départ pour la création, et non une obligation de suivre une campagne linéaire.

L'intégration de modèles narratifs plus riches demeure prospective. Voir [Population et personnages](Population-et-personnages), [Parcours et mécaniques de jeu](Parcours-et-mecaniques-de-jeu) et [Refonte urbaine](Refonte-urbaine-KC36).

## Critères de direction artistique proposés

- Préserver des repères distinctifs à distance et une lecture cohérente à pied.
- Donner la priorité aux chemins, seuils et usages avant le mobilier décoratif.
- Utiliser une palette, une typographie et un vocabulaire cohérents pour la ville.
- Évaluer les ambiances avec plusieurs réglages graphiques; ne pas confondre richesse et densité.
- Documenter les sources, permissions et versions des ressources utilisées.


**Références techniques :** [docs/00-fondations/vision.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/00-fondations/vision.md) · [docs/07-construction/bible-artistique.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/07-construction/bible-artistique.md) · [catalog/art_deco_assets.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/art_deco_assets.json) · [catalog/art_deco_contexts.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/art_deco_contexts.json) · [docs/09-refonte-urbaine/05_LANGAGE_VISUEL_V30_ET_SIGNALETIQUE.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/05_LANGAGE_VISUEL_V30_ET_SIGNALETIQUE.md).

## Référence propriétaire — snapshot du 7 décembre 2026

Contrat visuel KC36, à vérifier dans Studio.

### Explicit owner rules (DECIDED)

- **No camera-facing, floating, dynamically sized or giant billboard waypoint panels**; remove the B10 `BillboardGui` overlays rather than replacing them with smaller floating UI.
- **Do not label districts by clock times** (e.g. `SECTEUR 10 H`). Historical hour/cadran metadata may remain internal to the plan math only.
- Prefer **physical signage integrated into façade/parvis/ground architecture**, sized and placed at real-world coordinates, with readable foreground/background contrast.
- Landscape, coherent Art Deco rhythm, building massing, sidewalk and pedestrian access should be **visually superior or at least equal to V30** from matched camera viewpoints.
- Avoid random skyline clutter, buildings that appear suspended over roads or spawn, and too many accent materials/glass layers on mobile.

### Provenance and implementation caveat

`contrib/places/city/Wayfinding.luau` and its `src/server/B10Wayfinding.luau` packaged copy in original KC35 contain dynamic B10 markers. A separate KC35 visual hotfix/proposed corrected source was prepared; do **not** assume it was merged into the source archive used by an agent. Before coding, inspect the actual branch overlay and test for `BillboardGui` and hour labels.

Signage integration is owned by B10; B09 checks runtime/API and user-facing constraints. Institution branches provide destination title and threshold requirements, not city-wide sign-placement functions.

See `09-refonte-urbaine/05_LANGAGE_VISUEL_V30_ET_SIGNALETIQUE.md` (`../09-refonte-urbaine/05_LANGAGE_VISUEL_V30_ET_SIGNALETIQUE.md`) and `09-refonte-urbaine/decisions/ADR-019-SIGNALETIQUE_PHYSIQUE.md` (`../09-refonte-urbaine/decisions/ADR-019-SIGNALETIQUE_PHYSIQUE.md`).

Source du dépôt : `docs/10-ai-coordination/07_SIGNAGE_AND_VISUAL_STYLE.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
