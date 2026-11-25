# Population et personnages

KC36 rétablit une population répartie dans les six avenues plutôt que concentrée sur les anciens îlots résidentiels. Les 12 résidents hérités des lotissements désactivés ne sont pas réactivés.

| Type | Configuration cible |
|---|---:|
| Citoyens stylisés | 24 (4 par secteur) |
| R15 demandés | 18 (3 par secteur) |
| Emplacements planifiés | 42 (7 par secteur) |

`CityPopulationV36` calcule les positions à partir des directions de secteurs et des emprises institutionnelles; la génération et la réhydratation sont raccordées à `Citizens`. Les R15 dépendent des services Roblox et leur nombre réel peut être inférieur. Les parcours utilisent la navigation Roblox; les tests géométriques ne démontrent pas les déplacements effectifs dans le décor final.

Les personnages et ambiances rendent la ville vivante. Les invites ambiantes peuvent indiquer une fonctionnalité future; elles ne constituent pas une conversation dynamique avec un service kOA. L'intégration narrative Karacter demeure une perspective. Les mécanismes de l'avatar King Klown et des personnages locaux doivent être distingués des modèles d'apprentissage ou de simulation sociale.

Après installation ciblée de la population, vérifier le nombre effectivement créé, la dispersion, la collision avec le mobilier, la navigation, la visibilité sous StreamingEnabled et les performances sur mobile. Voir [Installation](Installation-Roblox-Studio) et [Qualification](Qualification-et-depannage).


**Sources dans le dépôt :** [docs/10-ai-coordination/15_NPC_POPULATION_V36.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/15_NPC_POPULATION_V36.md) · [src/server/CityPopulationV36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/CityPopulationV36.luau) · [src/server/Citizens.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/Citizens.luau) · [src/server/NativeR15Citizens.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/NativeR15Citizens.luau) · [src/server/PromptRouter.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/PromptRouter.luau).

## Présence et comportements

Le document de conception distingue les avatars de joueurs des personnages de décor, et prévoit des archétypes de guides, bibliothécaires, passants et agents d'accueil. Les états comportementaux envisagés incluent repos, déplacement, salutation et retour. Les personnages enrichissent l'espace sans se faire passer pour des utilisateurs réels. Un PNJ ne compte jamais comme participant humain à une décision ou preuve d'apprentissage. Les comportements narratifs avancés et la variation selon un scénario restent des pistes de développement.

**Références techniques :** [docs/01-produit/personnages.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/01-produit/personnages.md).
