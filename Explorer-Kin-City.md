# Explorer Kin City

La configuration KC36 organise la cité autour de la Place centrale, avec six secteurs périphériques. Les catalogues distinguent huit institutions et leurs destinations logiques.

## Quartiers

| Secteur | Identifiant | Domaine représenté |
|---|---|---|
| Place centrale | `central` | Accueil, gouvernance et organisation |
| keenKonnect | `keenkonnect` | Innovation et projets |
| ethiKos | `ethikos` | Délibération et consultation |
| Kreative | `kreative` | Arts, culture et mémoire |
| UCKK | `uckk` | Université et ressources |
| Ekole | `ekole` | Apprentissage et découverte des connaissances |
| KonnectED | `konnected` | Bibliothèque, parcours et mentorat |

## Institutions

| Institution | Identifiant permanent | Intérieur logique |
|---|---|---|
| Accueil | `central.city_hall` | `city_hall` |
| Observatoire EkoH | `central.ekoh_tower` | `ekoh_tower` |
| Grande Bibliothèque | `konnected.library` | `library` |
| Université King Klown | `konnected.university` | `campus` |
| Agora Korum | `ethikos.justice_palace` | `justice_palace` |
| Atelier Konstruct | `keenkonnect.innovation_lab` | `innovation_lab` |
| Galerie Konservation | `kreative.museum` | `museum` |
| Maison Orgo | `orgo.admin_center` | `orgo_center` |

Les pavillons symboliques des secteurs peuvent annoncer des services futurs; ils ne sont pas tous des bâtiments disposant d'un intérieur ou d'une API opérationnelle.

## Se déplacer

1. Rejoindre la cité et s'orienter grâce à la signalétique, aux repères et aux interfaces locales.
2. Choisir une institution ouverte et utiliser l'invite de proximité de sa porte. La Galerie Konservation reste intentionnellement fermée depuis la ville; sept entrées sont prévues ouvertes.
3. Explorer l'intérieur; utiliser la sortie signalée pour revenir à la ville.
4. Interagir avec un objet ou un terminal. Une action locale peut donner un résultat local; une fonction externe non connectée répond « Fonctionnalité à venir ».

Le mode configuré rassemble les intérieurs dans une seule Place. Les clés de destination historiques ne sont pas neuf expériences publiées. La signalétique KC36 privilégie les plaques physiques à deux faces et les noms de secteurs lisibles. Les anciens transports, marchés et quartiers sont conservés dans les sources, mais leur démarrage est désactivé dans l'urbanisme courant, hérité de la v31.

Sources : [catalog/districts.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/districts.json) · [catalog/buildings.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/buildings.json) · [src/server/init.server.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/init.server.luau) · [src/client/init.client.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/client/init.client.luau).


**Sources dans le dépôt :** [src/server/PromptRouter.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/PromptRouter.luau) · [src/server/B10WayfindingKC36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/B10WayfindingKC36.luau) · [catalog/places.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/places.json).

## Première visite proposée

Commencer par le centre civique, repérer deux avenues, choisir la Grande Bibliothèque et suivre son parcours narratif. Revenir à la ville, puis découvrir un autre lieu selon son intérêt. Ce trajet est un exemple à éprouver en jeu; il ne garantit pas l'état du serveur publié. Consulter [Institutions et quartiers](Institutions-et-quartiers) pour les vocations des bâtiments et [Parcours et mécaniques de jeu](Parcours-et-mecaniques-de-jeu) pour les activités. Les libellés historiques de certains objets dans Roblox peuvent encore différer du nom éditorial retenu par ce wiki.
