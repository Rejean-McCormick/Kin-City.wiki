# Intégration kOA

Kin City est une interface immersive, pas une copie des moteurs de kOA. Le mode autonome `WORLD_STUB` ne doit appeler aucune API métier kOA. `KOA_CONNECTED` est une perspective d'intégration, non une capacité de production établie.

## Registre des capacités

| Capacité | Propriétaire | Statut |
|---|---|---|
| `smartvote.ballots.browse` | `konnaxion.smart_vote` | stub / planned |
| `ekoh.profile.view` | `konnaxion.ekoh` | stub / planned |
| `konnected.catalog.browse` | `konnaxion.konnected` | stub / planned |
| `uckk.courses.browse` | `uckk.univers_cite` | stub / planned |
| `ethikos.consultation.list` | `konnaxion.ethikos` | stub / planned |
| `keenkonnect.projects.browse` | `konnaxion.keenkonnect` | stub / planned |
| `kreative.exhibits.read` | `konnaxion.kreative` | stub / planned |
| `orgo.tasks.browse` | `orgo.workflow` | stub / planned |

Les pavillons Ekole, Kristal et Konstellation apparaissent aussi dans le code de l'urbanisme comme aperçus. Cela n'établit pas une intégration active. Les modules pédagogiques, les connaissances structurées, les décisions et les tâches restent sous l'autorité de leurs propriétaires.

## Architecture cible (non connectée)

```mermaid
flowchart LR
  A[Roblox client] --> B[Serveur Kin City]
  B -. contrat futur .-> C[Facade autorisee]
  C -.-> D[Application proprietaire]
```

Une connexion future requiert un contrat versionné, une identité et des habilitations autorisées, une politique de diffusion Roblox, des validations, une gestion des erreurs et des preuves de qualification. Aucun jeton client, aucun accès direct aux tables métier, aucune écriture canonique fictive. Un score EkoH n'est pas une monnaie de jeu; un résultat Smart Vote n'est pas automatiquement une décision; Orgo possède ses tâches.

La connexion à un système externe doit être optionnelle et compatible avec l'autonomie des applications et le périmètre des publics concernés.

Sources : [catalog/capabilities.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/catalog/capabilities.json) · [docs/03-contrats/koa-futur.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/03-contrats/koa-futur.md) · [docs/06-gouvernance/adr/008-autorites-koa.md](https://github.com/Rejean-McCormick/Kin-City/blob/main/docs/06-gouvernance/adr/008-autorites-koa.md).

## Mission éducative : responsabilités cibles

Kontexte décrit les scénarios, Kompose prépare les missions et rôles, Akor prévalide les échanges pédagogiques, Ekole détient les objectifs et preuves d'apprentissage, Orgo orchestre les tâches autorisées, Konnaxion porte les espaces de collaboration et de décision. Karacter peut fournir des modèles narratifs. Interaction Kernel fournit les contrats; les extensions Worlds isolent les contextes selon leurs autorités. Kin City ne remplace aucun de ces moteurs. Ce découpage est une **orientation d'intégration**; aucun raccordement scolaire de bout en bout n'est établi par le snapshot Kin City. Voir [Missions éducatives](Missions-educatives).

## Règle d'intégration : ne pas déplacer l'autorité

Une interaction Roblox peut présenter une information ou demander une action; l'application propriétaire décide si cette action est autorisée et en confirme le résultat. Pour une future intégration, le contrat doit préciser l'identité, le contexte, le type d'opération, les données minimales, les erreurs, la confirmation et la traçabilité. Une indisponibilité externe doit préserver autant que possible l'exploration locale. Aucun identifiant de joueur ne doit être traité automatiquement comme un compte métier ou comme une autorisation scolaire.

## Référence propriétaire — snapshot du 7 décembre 2026

Décision d'architecture, pas de connexion effective.

### Décision

Konnaxion possède ses consultations/DecisionRecords, Orgo son opérationnel, UCKK le pédagogique, Koali la présentation.

### Vérification

Vérifier les manifestes touchés, l'absence de contournement de l'autorité et les tests indiqués dans `docs/05-qualification/acceptation.md`. Aucun statut « implémenté » n'est induit par ce document.

Source du dépôt : `docs/06-gouvernance/adr/008-autorites-koa.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
