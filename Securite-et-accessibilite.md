# Sécurité, accessibilité et contenus

## Sécurité

- Garder les secrets, jetons et clés hors dépôt et hors client.
- Vérifier côté serveur les actions, les objets autorisés, la distance, le rythme et les droits.
- Ne jamais afficher un succès métier si la capacité est indisponible.
- En `WORLD_STUB`, aucun transport de données vers les services kOA. Cette propriété doit être testée.
- Tester les permissions du Mode Création et les cas d'échec DataStore dans une copie dédiée.
- Signaler les vulnérabilités en privé aux mainteneurs, sans publier un exploit applicable à la Place ouverte.

## Accessibilité et publics

La vision prévoit l'accès sur PC, téléphone, tablette et, à qualifier, manette. Les actions de proximité doivent être utilisables sans visée précise, les interfaces lisibles et fermables, les sorties identifiables. Ne pas transmettre l'information uniquement par une couleur ou un son. Le français est la langue visible initiale; les clés restent indépendantes des traductions.

Pour les publics mineurs et les usages éducatifs, prévoir une supervision adaptée, une modération et des vérifications spécifiques avant déploiement. Ne pas présenter Kin City comme un environnement certifié sûr ou un service scolaire agréé en l'absence de preuve. Les politiques et règles de Roblox s'appliquent au canal; aucune collecte de mot de passe externe dans le jeu.

## Ressources

Respecter droits, attribution et permissions des assets. Un AssetId ne garantit ni licence ni disponibilité. Les contenus modérés ne doivent pas être contournés. Ne pas commiter les MP3 locaux. La licence du projet reste une décision du propriétaire; ne pas qualifier le code de libre ou open source sans licence applicable explicite.

Sources : [SECURITY.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/SECURITY.md) · [docs/01-produit/accessibilite.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/01-produit/accessibilite.md) · [docs/01-produit/politique-contenu.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/01-produit/politique-contenu.md) · [LICENSE-DECISION.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/LICENSE-DECISION.md).

## Spécificités KC36

La politique `ArtDecoPolicy.isTestTarget` interdit la Place de production aux installateurs de test; `isRuntimeTarget` autorise l'exécution dans la Place canonique sous les conditions configurées. L'atelier monde entier reste réservé au propriétaire et possède un journal distinct. Les interventions en production nécessitent une sauvegarde et une autorisation explicite. Tester les refus et la restauration, pas seulement les actions nominales. Voir [Atelier du monde](Atelier-du-monde).


**Sources dans le dépôt :** [src/server/ArtDecoPolicy.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/ArtDecoPolicy.luau) · [src/server/InteriorEditorV36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/InteriorEditorV36.luau) · [docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/10-ai-coordination/KC36_PRODUCTION_GATE_PORTES.md).

## Participation et inclusion

Prévoir des actions accessibles au clavier, à la manette et au tactile, des indications compréhensibles indépendamment de la couleur, une possibilité de retour et des alternatives lorsque l'activité collective est interrompue. Pour des activités encadrées, limiter la collecte au strict nécessaire et ne pas exposer les profils ou traces pédagogiques d'autres participants. Les besoins d'un public distant ou en situation de handicap doivent faire l'objet de tests réels; la seule possibilité de rejoindre un monde virtuel ne démontre pas son accessibilité.

## Référence propriétaire — snapshot du 7 décembre 2026

Exigences produit, non certification.

### Public

L'expérience se veut largement accessible à différents âges et capacités, sur PC, tablette, téléphone et éventuellement manette. L'accessibilité ne doit pas être confinée à la version Web future.

### Qualification

Tester au minimum sur écran large, téléphone/tactile et manette, avec polices agrandies dans l'environnement si disponibles. Consigner capture, appareil, résolution, interaction testée, résultat, problème connu. Les critères chiffrés d'ergonomie devront être établis et mesurés dans la campagne de qualification.

Source du dépôt : `docs/01-produit/accessibilite.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
