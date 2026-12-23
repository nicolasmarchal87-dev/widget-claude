# Mission : les images de Pilou

Dépôt : `nicolasmarchal87-dev/widget-claude`. Fais tout toi-même, jusqu'au dépôt des fichiers, sans rien demander à copier-coller ni à télécharger.

## Le modèle à suivre

Fais pour Pilou l'équivalent de ce que tu as fait pour Flora : même niveau de qualité, même méthode, même soin du détail.
Si tu n'as pas accès à ce travail, dis-le avant de commencer.

## Le héros

Pilou, un chiot bouvier bernois : robe noire, liste et poitrail blancs, joues et sourcils feu, oreilles tombantes.
Si tu as déjà une image de ce chien, reprends-la. Sinon crée-la, puis garde exactement la même apparence partout.
Le compagnon vit sur l'écran d'accueil d'un adulte : rendu riche et soigné, rien de low-cost ni d'enfantin.

## Fichiers attendus (liste exacte dans `manifest.json`)

Les images sont superposées (décor + chien + objet) : même lumière, même perspective, même échelle.

- `decors/` : 6 fonds 1024x1024 JPG, sans chien ni texte, sol dégagé en bas au centre, recadrables en bandeau horizontal
- `chien/` : 8 poses 768x768 PNG, fond réellement transparent, même cadrage, pattes sur la même ligne
- `objets/` : 12 objets 256x256 PNG transparents
- `maquette/` : le widget petit, moyen et grand, avec le nom « Pilou », trois jauges et les boutons Manger, Jouer, Dodo

## Contraintes

- Noms exacts, en minuscules, sans accents.
- Moins de 400 Ko par image.
- Aucun personnage ni logo existant.
- Le dépôt est public : n'y mets aucune information personnelle.

## Livraison

Commence par `decors/plage_bretonne.jpg`, `chien/assis.png` et `objets/gamelle.png`, vérifie leur cohérence, puis fais le reste.
Dépose tout dans ce dépôt, sur la branche `main`.
Termine par un fichier `LIVRAISON.md` : ce qui est fait, ce qui manque et pourquoi.
