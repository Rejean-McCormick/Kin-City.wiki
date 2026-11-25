# Activités et création

Les modules ci-dessous sont présents dans la livraison; les parcours et leurs effets restent à vérifier dans Roblox Studio puis, lorsque nécessaire, dans l'expérience publiée.

## Le livre sans dernière page

À la Grande Bibliothèque, le parcours narratif invite à retrouver trois fragments : **Observer, Relier, Imaginer**. Le joueur ouvre le livre, découvre les fragments puis revient à l'ouvrage. La fin relie la découverte individuelle à la construction collective. Le scénario, les textes et les ancrages sont versionnés dans [config/library_journey.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/library_journey.json).

## Expériences scientifiques

Le module [src/server/ScienceExperiments.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/ScienceExperiments.luau) prévoit des manipulations locales déterministes : optique, astronomie, écologie, leviers, eau, énergie, son et nature. Le serveur contrôle l'objet, la distance du joueur et le rythme des activations. Un résultat `LOCAL_SUCCESS` signifie que l'action locale a eu lieu, pas que l'apprenant a obtenu un crédit ou maîtrisé une notion.

## Culture et musique

KC36 conserve le cinéma extérieur, le lecteur indépendant et le bouton MUSIQUE. Le catalogue compte 49 titres répartis en quatre albums; 48 références d'assets Roblox sont renseignées. Cela n'implique pas que 48 pistes soient effectivement audibles : les droits, permissions et décisions de modération restent déterminants. *Univers-City* reste non liée selon le guide. Les MP3 locaux ne doivent pas être importés dans le dépôt.

## Activités et création dans KC36

Le parcours « Le livre sans dernière page » propose une station d'accueil, trois fragments (observer, relier, imaginer) et un retour au livre. Il s'agit d'une quête locale, pas d'une attestation de réussite scolaire. Les modules historiques de coopération sont présents, mais `CooperativeRuntime.start` n'est pas appelé par l'initialisation serveur courante : leur activation et leur jouabilité doivent être vérifiées avant de les annoncer comme disponibles.

Le Mode Création historique est maintenu pour les retouches autorisées. Le module `InteriorEditorV36` contient maintenant l'éditeur de monde entier (ville et intérieurs), distinct du mode historique. Voir [Atelier du monde](Atelier-du-monde) pour les opérations, protections et limites. Aucun accès administrateur n'est accordé aux visiteurs.

Voir également [Missions éducatives](Missions-educatives) pour le chantier de coquille générique; il ne s'agit pas d'un service scolaire connecté existant.


**Sources dans le dépôt :** [config/library_journey.json](https://github.com/Rejean-McCormick/Kin-City/blob/main/config/library_journey.json) · [src/server/LibraryJourneyRuntime.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/LibraryJourneyRuntime.luau) · [src/server/init.server.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/init.server.luau) · [src/server/InteriorEditorV36.luau](https://github.com/Rejean-McCormick/Kin-City/blob/main/src/server/InteriorEditorV36.luau).

## Découvrir, jouer ou contribuer

Les activités locales, les futures missions scolaires et les outils d'édition n'ont pas le même public ni les mêmes droits. Une promenade n'exige pas d'identité externe. Une activité locale doit pouvoir être comprise et quittée sans pénalité artificielle. Une modification de décor est une opération réservée aux personnes autorisées, et une preuve d'apprentissage appartient à un processus pédagogique distinct. Voir [Parcours et mécaniques de jeu](Parcours-et-mecaniques-de-jeu) et [Atelier du monde](Atelier-du-monde).
