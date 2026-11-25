# Parcours et mécaniques de jeu

## Une exploration libre avant tout

Kin City est conçue pour permettre une promenade sans objectif scolaire imposé. Les portes, les points d'intérêt, les mécanismes locaux, les personnages et les ambiances constituent plusieurs formes d'activité. Les modules actifs dans l'initialisation serveur ne prouvent pas à eux seuls que tous leurs objets sont accessibles dans la scène finale.

| Famille | État dans les sources KC36 |
|---|---|
| Navigation et portes | Runtime initialisé; parcours en jeu à qualifier |
| Récit de la bibliothèque | Runtime lancé par l'initialisation serveur |
| Mécanismes locaux et expériences scientifiques | Services initialisés; présence des objets à vérifier |
| Découverte et expositions vivantes | Services initialisés; couverture des scènes à vérifier |
| Musique et cinéma | Modules présents; permissions de médias à vérifier |
| Sculptures coopératives | Module disponible, mais pas démarré par l'initialisation courante |
| Tramways, ferries et commerces hérités | Modules conservés, non démarrés dans le mode urbain courant |

## Le livre sans dernière page : parcours de référence

Le visiteur commence au livre d'accueil dans la bibliothèque. La dernière page a disparu; trois fragments permettent d'achever l'histoire.

| Station | Action | Idée narrative |
|---|---|---|
| Accueil (`welcome`) | Ouvrir le livre | Définir le but de la quête |
| Mémoire (`memory`) | Lire un fragment | Observer ce qui existe |
| Rencontre (`connection`) | Lire un fragment | Relier des perspectives |
| Possibilité (`imagination`) | Lire un fragment | Imaginer une suite |
| Retour à l'accueil | Terminer le récit | Reconnaître les trois fragments et revenir à la ville |

```mermaid
flowchart TD
 A[Ouvrir le livre] --> B[Explorer les stations]
 B --> C{Trois fragments uniques?}
 C -- Non --> B
 C -- Oui --> D[Retour au livre]
 D --> E[Conclusion narrative]
 E --> F[Sortie vers la ville]
```

Le serveur maintient un état par joueur. Les fragments répétés ne font pas augmenter le compteur; une visite avant l'ouverture du livre ne valide pas le fragment. Le guide suggère le premier fragment non découvert. Le contrôle vérifie la zone `library`, la proximité (14 studs au plus), l'état du personnage et le rythme des requêtes. Les attributs `KinLibraryStoryCount` et `KinLibraryStoryTarget` exposent l'avancement au client. La réponse `LOCAL_STORY` ne constitue ni une note ni un crédit. L'état de la quête est en mémoire serveur, sans persistance scolaire démontrée.

## Coopération : une mécanique à réactiver et qualifier

Le module coopératif historique repose sur deux consoles différentes, deux joueurs distincts et une fenêtre de 14 secondes. Une seule personne ne peut pas activer les deux consoles; l'expiration ou le départ d'un partenaire entraîne une reprise. L'activation réussie produit un effet visuel collectif. Ce module n'est pas appelé par l'initialisation serveur actuelle : il ne faut pas le présenter comme une activité disponible dans la version publiée.

Une extension pédagogique pourrait répartir des informations entre rôles, ajouter une situation-problème et demander une justification collective. Il s'agit d'une proposition, distincte de la mécanique de synchronisation existante.

## Évaluer la qualité d'un parcours

Pour chaque activité, vérifier la clarté du but, les actions possibles, la progression observable, le retour en cas d'erreur, la possibilité de recommencer et l'accès aux sorties. Un parcours à deux joueurs exige des essais de départ, délai dépassé, action répétée et joueur non autorisé. Voir [Conception ludopédagogique](Conception-ludopedagogique) et [Qualification](Qualification-et-depannage).


**Références techniques :** [src/server/init.server.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/init.server.luau) · [config/library_journey.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/library_journey.json) · [src/server/LibraryJourneyRules.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/LibraryJourneyRules.luau) · [src/server/LibraryJourneyRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/LibraryJourneyRuntime.luau) · [src/server/CooperativeRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/CooperativeRuntime.luau) · [src/client/LibraryJourneyGuide.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/client/LibraryJourneyGuide.luau).
