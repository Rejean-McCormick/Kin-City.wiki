# Atelier du monde — KC36

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Le propriétaire seul édite les cibles visuelles : translation, rotation, duplication, effacement réversible, annulation/rétablissement; distance et cible sont vérifiées côté serveur. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


**État : code présent, qualification Play et persistance en ligne à vérifier.** La documentation initiale de l'atelier intérieur est historique : les modules courants `InteriorEditorV36` et `InteriorEditorClientV36` portent désormais la révision WORLD EDIT V1, qui vise les décors de la ville et des huit intérieurs.

## Utilisation prévue

Dans le menu Kin City, choisir **ATELIER • Modifier toute Kin City**, activer la sélection et choisir le mode objet entier ou pièce précise. Sélectionner un décor autorisé, utiliser les boutons de transformation, duplication, effacement (double confirmation), annulation ou rétablissement. Le panneau latéral est autonome et dispose d'un défilement; il se raccorde via `KinCityMenu.registerAction`.

## Autorité et protections

L'atelier est réservé au propriétaire désigné (ou créateur individuel de l'expérience selon le code). Le serveur indexe le décor généré, valide la sélection, la proximité et les opérations. Les ancres, portes, éléments techniques, scripts, PNJ, sièges, packages et objets protégés ne doivent pas être manipulés. L'éditeur ne modifie pas directement le Terrain Roblox. Le code limite notamment la portée à 160 studs, l'écart à l'origine à 600 studs, l'historique à 320 et les copies à 160. Ce sont des bornes de code, pas un audit de sécurité. Les protections d'objet entier et pièce doivent être éprouvées en jeu, notamment contre la rupture des circulations et des interactions.

## Persistance et compatibilité

Le journal courant utilise `KinCity_WorldEditorV36_v1`, clé `place_<PlaceId>`. L'ancien journal de l'atelier intérieur (`KinCity_InteriorEditorV36_v1`) et le Mode Création historique sont distincts. Aucune migration de données entre eux n'est démontrée ici. Le Mode Création ancien reste chargé; vérifier les interactions entre outils et la cohérence après reconstruction. Un DataStore inaccessible doit être signalé, et ne doit jamais être interprété comme une sauvegarde réussie.

L'installateur monde entier exige la Place principale et les modules précédents; il conserve leurs sources dans `ServerStorage.KC36WorldEditorBackupV1`. Voir [Installation](Installation-Roblox-Studio). Ne pas confondre restauration de scripts et restauration de données ou de décor.

## Validation nécessaire

Tester propriétaire/non-propriétaire, objet entier/pièce, copie, déplacement, rotation, effacement et annulation, refus d'une porte ou ancre, persistance après reconnexion, lisibilité sur écran réduit et impact sur les trajets. Tester en environnement autorisé avant publication. Les retouches artistiques ne changent pas à elles seules les catalogues canoniques : leur promotion exige une revue B09.


**Sources dans le dépôt :** [src/server/InteriorEditorV36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/InteriorEditorV36.luau) · [src/client/InteriorEditorClientV36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/client/InteriorEditorClientV36.luau) · [src/server/PlayerBuildServer.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/PlayerBuildServer.luau) · [tools/studio/KC36_INSTALL_EDITEUR_MONDE_COMPLET_RS.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/tools/studio/KC36_INSTALL_EDITEUR_MONDE_COMPLET_RS.luau) · [docs/10-ai-coordination/16_ATELIER_INTERIEUR_KC36.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/16_ATELIER_INTERIEUR_KC36.md).

## Séquence de travail recommandée

Choisir une copie de travail, noter l'identité du lieu et la version installée, sélectionner un objet non protégé, réaliser une transformation minimale et vérifier le retour visuel. Tester ensuite annulation/rétablissement, puis vérifier une reconnexion. Documenter les modifications à promouvoir dans les catalogues. Une sauvegarde de scripts ne suffit pas à protéger un décor ni le contenu d'un DataStore; conserver une sauvegarde indépendante et prévoir une restauration. Une modification esthétique ne doit pas masquer une porte ou réduire son dégagement. Voir [Refonte urbaine](Refonte-urbaine-KC36).

## Référence propriétaire — snapshot du 7 décembre 2026

KC36 : distinction entre Studio, sources et validation effective.

### État livré : code et installateur ; non encore validé en Play chez le propriétaire

Responsabilité : B09 (API/persistance/sécurité), B01–B08 (mobilier non interactif des institutions). B10 ne possède pas les intérieurs. Aucun changement à la bibliothèque Art déco centrale (121 sources).

### Expérience

Depuis un intérieur de Kin City, le propriétaire ouvre **ATELIER • Modifier l'intérieur** dans le menu. Activer **SÉLECTION**, cliquer/toucher un meuble, puis **DÉPLACER**, **ROTATION**, **DUPLIQUER** ou **EFFACER**. La suppression nécessite deux clics. **ANNULER** et **RÉTABLIR** portent sur l'historique de la Place. Téléphone et manette : sélection tactile ou R2 ; les commandes disposent de boutons.

Cette première passe adopte le principe d'un éditeur de construction LEGO Worlds, sans prétendre reproduire toutes ses fonctions : manipulation par grille **0,5 stud**, duplication et effacement d'objets entiers. La gomme de terrain, le pinceau libre, le redimensionnement des modèles et le placement à la souris avec silhouette fantôme ne sont pas implémentés.

Source du dépôt : `docs/10-ai-coordination/16_ATELIER_INTERIEUR_KC36.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
