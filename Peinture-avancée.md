Cette page complète [[Peinture]] :
- la tablette graphique ;
- la dynamique des empreintes et les presets ;
- la symétrie ;
- la ligne droite, la pipette ;
- la peinture dans la vue 2D ;
- les matériaux procéduraux au pinceau ;
- le relief.

Tout est enregistré dans les traits : un trait rejoué, variations aléatoires comprises, redonne exactement le même résultat.

## Tablette graphique

Sous Windows, la tablette passe par **Windows Ink** : rien à installer ni à configurer dans Patine. La console indique au lancement « tablet service connected ».

- Quand le stylet approche de la fenêtre, c'est **lui** qui peint, avec sa **pression** et son **inclinaison**. Les clics de souris que Windows simule pour le stylet sont ignorés : un trait n'est jamais peint deux fois.
- La souris reste utilisable ; elle peint à pleine pression.
- Le stylet peint aussi dans la vue 2D.

### Courbes de pression

Section **Dynamique** de la brosse, **Pression du stylet** : trois courbes disent ce que la pression change.

| Courbe | Par défaut | Effet |
| --- | --- | --- |
| **Taille** | Linéaire | Appuyer fort élargit le trait |
| **Flux** | Désactivée | Appuyer fort dépose plus de peinture |
| **Opacité** | Désactivée | Appuyer fort rend le trait plus couvrant |

Dans l'éditeur de courbe :
- on **glisse les points** ;
- **double-clic** ajoute un point, **clic droit** en retire un ;
- **Linéaire** et **Désactivée** réinitialisent la courbe.

En abscisse, la pression (de 0 à 1) ; en ordonnée, le facteur appliqué à la taille, au flux ou à l'opacité.

| | |
| --- | --- |
| ![Pression simulée de 0,05 à 1, puis 0,05](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_pressure-view.jpg) | ![Dynamique, courbe de pression et symétrie](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_panel-panel.jpg) |

**L'inclinaison du stylet oriente les dabs** : cochée, l'empreinte tourne selon la direction dans laquelle le stylet penche. C'est utile avec l'alpha **Biseau**, pour un trait de calligraphie.

## Dynamique

Pour un trait moins mécanique, section **Dynamique** :

| Réglage | Effet |
| --- | --- |
| **Variation de taille** | Chaque empreinte a une taille un peu différente |
| **Variation d'angle** (°) | Chaque empreinte tourne au hasard |
| **Variation de flux** | Chaque empreinte dépose plus ou moins de peinture |
| **Dispersion** | Les empreintes s'écartent du trait, perpendiculairement |
| **Suivre la trajectoire** | L'empreinte tourne avec la direction du trait |

Chaque trait tire sa propre **graine** aléatoire : deux traits identiques au geste près diffèrent, mais un même trait annulé puis rétabli est identique.

## Presets

La liste **Preset** propose six brosses toutes réglées :

| Preset | Caractère |
| --- | --- |
| **Standard** | Brosse ronde, la pression règle la taille |
| **Aérographe** | Large, très douce, flux faible ; la pression règle le flux |
| **Feutre dur** | Bord net ; la pression règle l'opacité |
| **Craie** | Alpha grain, variations de taille, d'angle et de flux |
| **Éclaboussures** | Alpha éclaboussure, dispersion et variations |
| **Rayures** | Petit biseau qui suit la trajectoire |

| | | | |
| --- | --- | --- | --- |
| ![Craie](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_chalk-view.jpg) | ![Éclaboussures](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_splatter-view.jpg) | ![Rayures](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_scratches-view.jpg) | ![Aérographe](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_airbrush-view.jpg) |
| Craie | Éclaboussures | Rayures | Aérographe |

Un preset livré règle le comportement de la brosse, mais **garde votre matériau** (couleurs, canaux cochés).

**Vos presets** : tapez un nom, puis **Enregistrer**. Le preset garde toute la brosse, matériau compris, et apparaît sous les presets livrés. **Supprimer** retire le preset choisi. Les presets sont des fichiers texte (RON), donc faciles à partager :
- Windows : `%APPDATA%\Patine\presets` ;
- Linux : `~/.local/share/patine/presets`.

## Symétrie

Section **Symétrie** de la brosse :
- **Miroir X, Y, Z** : chaque coche ajoute une copie miroir du trait, de l'autre côté du plan qui passe par l'origine de l'objet ;
- **Copies radiales** : N copies tournées autour de l'axe vertical (Y) ;
- miroirs et copies radiales se combinent, dans la limite de 16 copies au total ; au-delà, un avertissement s'affiche ;
- **L** active ou coupe le miroir X.

Chaque copie peint comme si le trait avait été fait de l'autre côté, avec ce que la caméra y verrait. Les copies apparaissent en direct, même hors de l'écran.

| | |
| --- | --- |
| ![Miroir X sur le casque](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_symmetry_helmet-view.jpg) | ![6 copies radiales sur la lanterne](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_symmetry_lantern-view.jpg) |
| Miroir X : deux traits peints sur le côté gauche | Radial 6 : un seul trait sur le pied |

La symétrie suppose un modèle **symétrique autour de son origine**, centré dans votre logiciel de modélisation. Elle ne s'applique pas dans la vue 2D.

## Ligne droite

**Maj + clic** trace une ligne droite depuis la fin du trait précédent jusqu'au clic, puis le trait continue si on garde le bouton enfoncé. Si la caméra a bougé depuis le trait précédent, le clic commence un trait ordinaire.

![Un trait, puis Maj + clic](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_line-view.jpg)

## Pipette

**I** (ou l'outil **Pipette**), puis un clic sur le modèle : la brosse prend la valeur de chaque canal sous le curseur, telle qu'on la voit, après composition de tous les calques. Pour un masque, elle prend le gris du masque. Patine revient ensuite à l'outil précédent.

La pipette fonctionne aussi dans la vue 2D.

## Peindre dans la vue 2D

Dans l'onglet **Vue 2D**, le clic gauche glissé peint **directement sur les UV**, avec un curseur rond. La molette et le clic milieu gardent le zoom et le panoramique. Le trait apparaît au même endroit sur le modèle dans la vue 3D.

![Un trait peint dans la vue 2D](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_uv-view.jpg)

C'est la bonne façon de peindre un motif aligné sur un îlot UV : une étiquette, une bande.

## Peindre un matériau procédural

Section **Matériau** de la brosse : **Procédural** remplace les valeurs uniformes par un matériau de la bibliothèque, avec ses paramètres et sa projection. Pour un masque, ce sera un bruit ou un motif. Le pinceau révèle alors le matériau là où il passe.

![Cuivre procédural peint au pinceau](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_material-view.jpg)

## Relief

Cochez seulement **Hauteur** dans les canaux de la brosse : une valeur positive bombe la surface, une valeur négative la creuse. Le relief apparaît **en direct** dans la vue 3D, combiné au canal Normale. Le curseur **Force du relief** du panneau Texture sets l'accentue ou l'atténue.

| | |
| --- | --- |
| ![Hauteur peinte, force du relief 3](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_height-view.jpg) | ![Le réglage Force du relief](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_height-panel.jpg) |

## Performances

Sur une RTX 3080 Ti, une empreinte de 80 px sur un calque au milieu de 20 calques 4K s'affiche :
- en **2,4 ms** en moyenne ;
- en **7,9 ms** en moyenne avec 16 copies de symétrie.

`patine_cli bench paint` mesure votre machine : voir [[Ligne de commande]].
