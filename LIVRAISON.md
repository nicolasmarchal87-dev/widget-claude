# Livraison des illustrations de Pilou

**Les 26 ressources du manifeste et les trois maquettes sont livrées.** Aucune ressource attendue ne manque.

## Direction artistique

Pilou est un chiot bouvier bernois original, tricolore, au rendu peint naturaliste et chaleureux. Le modèle assis a servi de référence aux sept autres poses. Le trio plage bretonne / Pilou assis / gamelle a été créé et contrôlé en superposition avant les déclinaisons. Les lieux et objets partagent une lumière douce venant du haut à gauche, des textures détaillées et une palette chaleureuse, sans personnage ou logo existant ni information personnelle.

## Intégration dans le widget

- Décors : JPG 1024 × 1024, cadrage avec horizon/décor dans la partie haute et sol libre en bas. Pour une bande horizontale, utiliser un recadrage centré vers le bas (object-fit: cover; object-position: 50% 57%).
- Chien : PNG 768 × 768 avec transparence alpha réelle. Tous les points de contact des poses sont alignés à **y = 679 px** (dernière ligne non transparente), soit environ 88,5 % de la hauteur. Même échelle générale ; les poses couchées sont volontairement moins hautes. Positionner le canevas entier, plutôt que rogner chaque pose à l'affichage.
- Objets : PNG 256 × 256 transparents, centrés, détourages indépendants. Les objets sont normalisés pour la lisibilité ; régler leur taille en scène selon la taille physique attendue. Par exemple, pour une largeur de canevas chien de 100 %, gamelle ≈ 30 %, balle ≈ 18 %, coussin ≈ 75 %, coquillage ≈ 13 %. Aligner leur bord inférieur au sol lorsque nécessaire. Ajouter une légère ombre de contact au rendu, et non dans les fichiers transparents.
- Maquettes : petit 512 × 512, moyen 1024 × 512, grand 1024 × 1024. Elles utilisent réellement les images livrées, avec les jauges Satiété / Joie / Énergie et les boutons Manger / Jouer / Dodo. Les valeurs sont des exemples ; les maquettes sont des images, pas une application fonctionnelle.

## Contrôles effectués

Vérification du manifeste, dimensions, format, poids strictement inférieur à 400 000 octets, transparence réelle et absence de composant parasite significatif dans les PNG, ancrage commun des chiens. Contrôle visuel des six décors, huit poses, douze objets et trois maquettes. Les illustrations sont de nouvelles créations ; les fichiers d'origine du travail de référence n'ont pas été déposés dans le dépôt public.

**29 images · 5 073 486 octets au total · plus gros fichier : 382 197 octets.**

| Fichier | Pixels | Octets |
|---|---:|---:|
| `chien/assis.png` | 768 × 768 | 382 197 |
| `chien/content.png` | 768 × 768 | 376 604 |
| `chien/dort.png` | 768 × 768 | 330 071 |
| `chien/faim.png` | 768 × 768 | 371 628 |
| `chien/joue.png` | 768 × 768 | 93 590 |
| `chien/mange.png` | 768 × 768 | 85 989 |
| `chien/promenade.png` | 768 × 768 | 91 705 |
| `chien/triste.png` | 768 × 768 | 375 593 |
| `decors/foret.jpg` | 1024 × 1024 | 341 341 |
| `decors/jardin.jpg` | 1024 × 1024 | 330 756 |
| `decors/maison.jpg` | 1024 × 1024 | 269 251 |
| `decors/marche.jpg` | 1024 × 1024 | 344 655 |
| `decors/nuit_etoilee.jpg` | 1024 × 1024 | 284 633 |
| `decors/plage_bretonne.jpg` | 1024 × 1024 | 226 278 |
| `maquette/grand.jpg` | 1024 × 1024 | 236 146 |
| `maquette/moyen.jpg` | 1024 × 512 | 116 636 |
| `maquette/petit.jpg` | 512 × 512 | 69 814 |
| `objets/balle.png` | 256 × 256 | 91 520 |
| `objets/bonnet.png` | 256 × 256 | 75 325 |
| `objets/cadeau.png` | 256 × 256 | 70 347 |
| `objets/carte_postale.png` | 256 × 256 | 65 872 |
| `objets/champignon.png` | 256 × 256 | 71 041 |
| `objets/coquillage.png` | 256 × 256 | 74 678 |
| `objets/coussin.png` | 256 × 256 | 45 445 |
| `objets/gamelle.png` | 256 × 256 | 48 822 |
| `objets/laisse.png` | 256 × 256 | 70 658 |
| `objets/lanterne.png` | 256 × 256 | 48 525 |
| `objets/medaille.png` | 256 × 256 | 48 177 |
| `objets/os.png` | 256 × 256 | 36 189 |

## Limites

Les maquettes ne valident pas encore la taille en points, le rendu ou les interactions sur un véritable écran d’accueil mobile. Le code du widget, son comportement et son installation ne font pas partie de cette livraison graphique.
