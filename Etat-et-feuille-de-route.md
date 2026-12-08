# État et feuille de route — KC36

> **Actualisation — 7 décembre 2026:** KC36 ALIGNEMENT-1 est la référence de migration du 27 octobre ; le dépôt source ne contient pas la Place Roblox active ni une preuve de publication. Voir [KC36 Alignement et qualification](KC36-Alignement-et-qualification). Les éléments datés ci-dessous restent des références historiques dans leur périmètre.

Référence : snapshot source du 24 novembre 2026. Les documents historiques ne décrivent pas tous le dernier état. Le code courant prime pour ce qui est inspectable; les décisions produit et contrats restent normatifs. Ni HEAD GitHub ni la Place réelle n'ont été vérifiés pour cette révision du wiki.

| Domaine | État |
|---|---|
| Runtime KC35 / intégration B09 | Présent dans les sources KC36 |
| Fondations, pavage et plaques KC36 | Corrections de source présentes; validation visuelle à confirmer |
| Parcelles et voirie | Refonte globale proposée; six conflits documentés |
| Population | Planificateur et installation ciblée présents; nombre réel non mesuré ici |
| Atelier monde entier | Sources et installateur présents; Play/persistance à qualifier |
| Portes production | Correctif runtime présent; preuve de fonctionnement en ligne non fournie |
| Museum B07 | Entrée bloquée par décision et code serveur |
| Multi-Place | Neuf destinations logiques, IDs non configurés; qualification non établie |
| Capacités kOA | Stubs; raccordement futur |
| Missions éducatives | Orientation de conception; chaîne externe non qualifiée |
| Licence et assets | Décisions/droits à vérifier; aucun contournement de modération |

## Priorités proposées

1. Consolider la base canonique KC36 et conserver l'historique Git; synchroniser README et wiki.
2. Vérifier l'état de la Place et les migrations réellement installées, sans écraser les retouches locales.
3. Qualifier portes, sols, population et éditeur, puis traiter les six conflits spatiaux selon B09/B10.
4. Développer et valider les mécaniques éducatives réutilisables, sans conditionner l'exploration libre à une connexion externe.
5. Qualifier progressivement les adaptateurs kOA et la navigation multi-Place lorsque les autorités et conditions sont réunies.

Ce sont des priorités proposées, non un calendrier de livraison. Voir [Refonte urbaine](Refonte-urbaine-KC36), [Qualification](Qualification-et-depannage) et [Missions éducatives](Missions-educatives).


**Sources dans le dépôt :** [AGENTS.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/AGENTS.md) · [docs/10-ai-coordination/11_KNOWN_ISSUES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/11_KNOWN_ISSUES.md) · [docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/09-refonte-urbaine/09_KC36_IMPLEMENTATION_ALIGNEMENT_1.md) · [src/server/InteriorEditorV36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/InteriorEditorV36.luau).

## Préserver la continuité de Kin City

Une première étape consolide la ville, les lieux et les mécaniques existantes. Une seconde vise la généralisation des missions, avec un prototype et un scénario alternatif. Une troisième pourra raccorder des services autorisés et qualifier les parcours distribués. Ces étapes sont des propositions de priorisation, non des promesses calendaires. La cohérence du nom public Kin City est une décision éditoriale de ce wiki; les anciens libellés inscrits dans le code ou dans une Place doivent être migrés séparément et sans modifier les identifiants permanents.
