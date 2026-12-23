# Qualification et dépannage

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Le journal KinCity_WorldEditorV36_v1 demeure distinct de l’ancien atelier intérieur, non migré. Les composants techniques marqués restent protégés, et le terrain n’est pas éditable par cet outil. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


## Deux barrières de preuve : KC36

L'ADR 016 distingue explicitement A (schémas et plans hors moteur) de B (qualification Roblox en conditions réelles). KC36 consolide des sources et la coordination des dix branches ; ce n'est ni un nouveau build Roblox certifié ni une publication des neuf Places. Le code de scène, les HUD client et les catalogues ne remplacent pas l'inspection de la Place réellement installée.

| Barrière | Preuve attendue | Conclusion permise |
|---|---|---|
| A | Contrats, validations spatiales, tests hors moteur, provenance | Cohérence du paquet source |
| B | Inspection et essais sur la configuration Roblox concernée | Résultat limité au build, environnement et parcours réellement testés |
| Promotion | Revue explicite des preuves et blocages | Décision de publication distincte |

Les téléportations nécessitent une qualification dans leur environnement Roblox. Conserver les références KC34/KC35, les résultats datés et les preuves de migration KC36 sans les requalifier par simple changement de version. Voir [KC36 Alignement et qualification](KC36-Alignement-et-qualification).

### Repères dans le snapshot (lecture statique)

- `src/server/CityPopulationV36.luau`
- `src/server/B10WayfindingKC36.luau`
- `src/client/InteriorEditorClientV36.luau`
- `tests/test_kc36_alignment.py` — `read`, `KC36Alignment`
- `tests/test_kc36_production_gate.py` — `ProductionPolicySourceTests`

Documentation propriétaire: `README_KC36_AI_DOCS.md`, `docs/06-gouvernance/adr/016-qualification-deux-barrieres.md`. Les fichiers de test sont des références présentes, non des tests réexécutés.

Ne pas confondre tests hors moteur, inspection en Studio, qualification client publié et décision de promotion. Aucun test Roblox ni nouveau test de code n'a été exécuté pour la rédaction de ce wiki.

## Vérification hors Studio

Depuis la racine, avec les dépendances de développement installées :

```shell
python tools/validate_catalog.py
python tools/validate_spatial.py
python tools/b09_verify_consolidation.py
python tools/b09_recipes.py --repo .
python -m unittest discover -s tests -p "test_b09_integration.py"
python -m unittest discover -s tests -p "test_kc36_alignment.py"
python -m unittest discover -s tests -p "test_kc36_population_geometry.py"
```

Le rapport historique de consolidation indique 20 tests d'intégration B09, 10 de consolidation et 3 de diffusion B07 réussis. Le rapport d'alignement du 27 octobre indique 49 tests ciblés réussis. Ne pas additionner ces nombres comme s'il s'agissait d'une suite unique exécutée sur le dernier snapshot. Certaines dépendances ou tests historiques peuvent demander un environnement particulier.

## Portes de qualification

| Gate | Contrôle |
|---|---|
| A — Sources | Contrats, 23 fichiers gelés, clés Place, ancres, contributions et autorisations |
| B — Plan urbain | Emprises disjointes, accès et surfaces; outillage général encore proposé |
| C — Studio | Sols, collision, portes, ergonomie, PNJ, performance et accessibilité |
| D — Client publié | Staging multi-Place, téléportation, droits d'assets, erreurs et retours |
| E — Acceptation | Décision humaine B09 et propriétaire, preuves, risques et restauration |

Les sept entrées publiques prévues et huit retours doivent être vérifiés selon le contexte. L'entrée musée doit rester refusée. `KinBuildState=Ready` et `KinBranchRuntimeState=Ready` ne valident pas toutes les gates.

## Dépannage

| Symptôme | Action |
|---|---|
| Scène visible, portes inactives, `production interdite` | Examiner Output; le correctif runtime KC36 traite ce blocage précis. Voir [Installation](Installation-Roblox-Studio). |
| Gazon qui scintille | Examiner les autorités de surface et tester caméra/graphismes; ne pas ajouter des dalles arbitraires. |
| PNJ concentrés ou absents | Vérifier installation Population et logs; R15 dépend des services Roblox. |
| Atelier absent ou sauvegarde refusée | Vérifier version du module, droits, `registerAction`, Output et DataStore. Ne pas écraser les journaux. |
| Audio ou vidéo indisponible | Contrôler droits et modération; pas de lecture YouTube directe dans VideoFrame. |
| HTTP 403 ou publication incertaine | Sauvegarder, contrôler permissions/version, ne pas relancer une installation destructrice. |

Comparer les captures avant/après dans des conditions reproductibles; mesurer chargement, mémoire et fluidité mobile sans inventer de résultats. Les six conflits route/bâtiment restent à traiter.


**Sources dans le dépôt :** [VALIDATION_KC36_REPO.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/VALIDATION_KC36_REPO.md) · [docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md) · [docs/10-ai-coordination/10_QUALITY_GATES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/10_QUALITY_GATES.md) · [docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md).

## Fiche de preuve recommandée

Pour chaque test, noter la révision, l'environnement (hors moteur, Studio ou client publié), l'appareil, le scénario, le résultat attendu, le résultat observé et la pièce justificative. Un échec ou un test non exécuté doit rester visible. Les parcours éducatifs nécessiteront également une évaluation pédagogique distincte des mesures techniques. Voir [Conception ludopédagogique](Conception-ludopedagogique).
