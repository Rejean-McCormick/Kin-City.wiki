# Installation Roblox Studio — KC36

> Le dépôt source, la Place `.rbxl`, le Package Roblox lié et la version publiée sont quatre objets distincts. Copier les sources ou publier le wiki ne modifie pas la Place. Ne pas utiliser l'ancien installateur intégral v31.9.7 pour mettre à niveau une Place KC36.

## Avant toute intervention

1. Identifier la version réellement installée et la Place ouverte. Arrêter Play et sauvegarder une copie `.rbxl` indépendante.
2. Conserver le Package lié `ServerStorage.KinCityArtDecoLibrary`; l'observation Studio historique rapporte 121 modèles et 463 MeshParts. Ne pas le reconstruire ou le remplacer à partir des GLB sans procédure approuvée.
3. Choisir uniquement le script compatible avec l'état de la Place. Les sauvegardes internes ne remplacent pas la copie `.rbxl`.

## Choisir la migration adaptée

| Intervention | Script dans le dépôt | Cible / précautions |
|---|---|---|
| Alignement sols et plaques | `studio/KC36_INSTALL_ALIGNEMENT_COMMAND_BAR.luau` | Copie locale PlaceId=0 marquée test, StreamingEnabled et Package conformes; reconstruction protégée |
| Audit après alignement | `studio/KC36_AUDIT_APRES_MIGRATION_RS.luau` | Lecture seule; vérifier PASS, puis inspection Play |
| Population | `tools/studio/KC36_INSTALL_POPULATION_RS.luau` | Installation ciblée, sauvegarde des sources, pas de reconstruction intégrale |
| Portes / runtime production | `tools/studio/KC36_CORRIGER_PRODUCTION_PORTES_RS.luau` | Place principale uniquement, correctif ciblé; ne pas confondre autorisation runtime et installateur test |
| Atelier initial | `tools/studio/KC36_INSTALL_ATELIER_INTERIEUR_RS.luau` | Étape historique; vérifier compatibilité, ne pas rétrograder le monde entier |
| Atelier monde entier | `tools/studio/KC36_INSTALL_EDITEUR_MONDE_COMPLET_RS.luau` | Place principale; exige modules atelier et monde KC36 déjà présents; sauvegarde les sources remplacées |

Ne pas exécuter mécaniquement toutes les lignes : chaque script a ses préconditions. Lire le script et la documentation associée, vérifier la révision des modules installés. Les correctifs UI V2/V2B sont historiques face au client monde entier; ne pas réinstaller une ancienne version par-dessus lui.

## Procédure d'alignement sur copie locale

Ouvrir une copie de travail, Play arrêté. Depuis un éditeur texte, copier le script d'alignement intégral dans la **Command Bar** (pas un script gameplay). Rechercher `KC36 VALIDÉ`, `KC36 OK`, puis exécuter l'audit en lecture seule. En cas de refus ou erreur, arrêter et analyser Output; ne pas relancer en boucle. Conserver `ServerStorage.KC36AlignmentBackup` et la copie indépendante. Inspecter les sols, la Maison Orgo, l'Agora Korum, l'accueil/Kreative et les six kiosques EkoH en Play.

## Publication

La Place principale référencée est `72097868581669`, univers `10772014442`. La correction runtime n'autorise pas les installateurs de test en production. Pour toute modification de la Place principale, obtenir l'accord du propriétaire, sauvegarder, contrôler Play et les journaux, puis publier uniquement après validation. Vérifier la version sur un nouveau serveur. HTTP 403 ou refus de modération ne se résolvent pas par une réinstallation.

Les neuf PlaceIds du catalogue restent `null`; aucune publication multi-Place n'est démontrée. Voir [Qualification](Qualification-et-depannage).


**Sources dans le dépôt :** [MISE_A_JOUR_KC36_LIRE_EN_PREMIER.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/MISE_A_JOUR_KC36_LIRE_EN_PREMIER.md) · [docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md) · [docs/10-ai-coordination/15_NPC_POPULATION_V36.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/15_NPC_POPULATION_V36.md) · [tools/studio/KC36_INSTALL_EDITEUR_MONDE_COMPLET_RS.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/tools/studio/KC36_INSTALL_EDITEUR_MONDE_COMPLET_RS.luau) · [config/place_ids.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/place_ids.json).

## Journal minimal d'intervention

Noter le fichier Place de départ, la révision source, le script choisi, ses préconditions, les messages Output, les contrôles effectués en Play et le chemin de la sauvegarde. Ne pas publier à partir d'une copie de test non identifiée. Si les versions du module et de l'installateur divergent, arrêter et vérifier les sources plutôt que d'essayer plusieurs scripts successivement.

## Référence propriétaire — snapshot du 7 décembre 2026

Barrière de production : vérifier dans Studio avant publication.

### Correction durable

- `ArtDecoPolicy.isTestTarget` reste **strictement inchangé** et interdit toujours le PlaceId de production aux installateurs de test.
- `ArtDecoPolicy.isRuntimeTarget` autorise le seul `config.production_place_id`, sans dépendre du marqueur `KinArtDecoTestPlace`, ou bien une Place de test déjà autorisée et explicitement marquée.
- `ArtDecoAssets.allowed` et `checkTarget` s'appuient sur cette autorisation de runtime. En production, `checkTarget` vérifie le Package central et l'attribut 121/121.
- Aucun changement aux entrées, ancrages, bâtiments, structures, 121 GLB, lecteurs musique, PNJ ou contrats B01–B10.

Source du dépôt : `docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
