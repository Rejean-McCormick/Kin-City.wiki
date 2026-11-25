# Contribuer

Le wiki est un point d'entrée; les contrats et ADR du dépôt restent la référence. Avant de proposer une modification, consulter la version du code, les décisions structurantes et les critères de qualification.

## Flux recommandé

1. Identifier le besoin et son identifiant `KC-REQ-*`, puis l'ADR applicable si nécessaire.
2. Modifier les manifestes ou les modules responsables, pas une copie de l'installateur généré.
3. Préserver les identités permanentes, les frontières des capacités, les retours et les scénarios d'erreur.
4. Valider le catalogue et la géométrie; exécuter les tests pertinents et documenter les résultats réels.
5. Régénérer l'installateur si les sources concernées ont changé. Vérifier les diffs.
6. Proposer une pull request avec intention, portée, avant/après, compatibilité, tests, risques, performance et plan de restauration.

## Documentation

- Langue principale : français; identifiants techniques stables en ASCII.
- Distinguer décisions, cibles, futur, éléments observés et qualification.
- Documenter versions, droits et provenance des ressources.
- Actualiser le wiki lors d'une modification de la livraison; ne pas remplacer la documentation normative par un résumé.

Références : [CONTRIBUTING.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/CONTRIBUTING.md) · [Registre ADR](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/06-gouvernance/adr/README.md) · [Acceptation](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/05-qualification/acceptation.md) · [LICENSE-DECISION.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/LICENSE-DECISION.md).

## Coordination KC36

Les travaux passent par B01–B10, avec B09 responsable des contrats partagés. Voir [Coordination B01–B10](Coordination-B01-B10). Toute intervention sur la Place réelle est une opération distincte du commit Git. Conserver la provenance, les backups, les anciennes versions dans Git, et n'utiliser aucun installateur historique comme substitut à la migration ciblée. La base canonique proposée est `Kin-City` après promotion de KC36; le wiki décrit cette base, sans attester que la fusion a eu lieu.


**Sources dans le dépôt :** [AGENTS.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/AGENTS.md) · [docs/10-ai-coordination/01_SOURCE_OF_TRUTH.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/01_SOURCE_OF_TRUTH.md) · [docs/10-ai-coordination/02_BRANCH_MATRIX.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/02_BRANCH_MATRIX.md).

## Règle éditoriale du wiki

Employer **Kin City** comme nom du produit, de la ville et de l'expérience. Les noms propres des institutions et des applications propriétaires conservent leur signification. Les pages publiques ne doivent pas recopier les travaux universitaires, des secrets locaux ou des traces privées. Chaque affirmation de disponibilité doit indiquer son niveau de preuve. Le dépôt source et le wiki sont synchronisés séparément par le mainteneur.
