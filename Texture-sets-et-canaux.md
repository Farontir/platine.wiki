## Texture sets

Chaque matériau du mesh est un **texture set** : un ensemble de textures, une par **canal**, avec sa propre résolution et sa propre [[pile de calques|Calques]]. Le texture set **courant**, choisi par un clic dans le panneau **Texture sets**, est celui que montrent les panneaux Calques et Vue 2D.

## Canaux

| Canal | Contenu | Format |
| --- | --- | --- |
| **Couleur de base** | Couleur (albedo), sans éclairage | Couleur |
| **Metallic** | 0 : diélectrique (plastique, bois…) ; 1 : métal | Niveau de gris |
| **Roughness** | 0 : reflets nets, comme un miroir ; 1 : reflets diffus | Niveau de gris |
| **Normale** | Orientation fine de la surface, dans l'espace tangent | Vecteur |
| **Hauteur** | Relief, de −1 à 1, transformé en normale à l'affichage | Niveau de gris |
| **Occlusion ambiante** (facultatif) | Assombrissement des creux | Niveau de gris |
| **Émissif** (facultatif) | Lumière émise | Couleur |
| **Opacité** (facultatif) | Transparence | Niveau de gris |
| **Utilisateur 0 à 3** (facultatifs) | Données libres (masques d'export…) | Niveau de gris |

Un nouveau projet a les cinq premiers. Pour chaque canal, le panneau **Texture sets** donne :
- sa **valeur par défaut** : une couleur ou un curseur ; la normale reste à plat, (0, 0, 1) ;
- la **corbeille**, qui retire le canal.

**Ajouter un canal** propose les canaux qui manquent.

![Le panneau Texture sets](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m4_texture_sets-panel.jpg)

Sans calque, un texture set montre ses valeurs par défaut. Chaque [[calque|Calques]] se pose par-dessus.

### Ce que font metallic et roughness

| | | |
| --- | --- | --- |
| ![Laiton](https://raw.githubusercontent.com/wiki/Farontir/platine/images/material_metal-view.jpg) | ![Plastique](https://raw.githubusercontent.com/wiki/Farontir/platine/images/material_plastic-view.jpg) | ![Métal brossé](https://raw.githubusercontent.com/wiki/Farontir/platine/images/material_rough_metal-view.jpg) |
| Metallic 1, roughness 0,25 : laiton | Metallic 0, roughness 0,45 : plastique | Metallic 1, roughness 0,85 : métal brossé |

## Résolution

La liste **Résolution** de chaque texture set va de **512 × 512 à 8192 × 8192**. Changer la résolution recalcule tout, nettement : les calques procéduraux et la peinture sont réévalués à la nouvelle taille, pas agrandis. Voir [[Résolution et export]].

Le pied du panneau donne la **mémoire graphique** des canaux. Une texture 4096² coûte 128 Mo par canal couleur et 32 Mo par canal en niveaux de gris.

## Force du relief

Quand le texture set a un canal **Hauteur**, le curseur **Force du relief** règle la profondeur du relief dans la vue 3D. La hauteur est convertie en temps réel en une normale d'ombrage, combinée au canal Normale. Voir [[Peinture avancée]].

## Modes d'affichage

Pour regarder un canal tel qu'il est stocké, sans éclairage ni tone mapping :

| Touche | Effet |
| --- | --- |
| **F1** | Basculer entre le matériau éclairé et le **canal isolé** |
| **C** | Passer au canal suivant du texture set courant |
| **M** | Afficher le **masque** du calque sélectionné ([[Masques]]) |

La liste **Mode d'affichage** du panneau Paramètres d'affichage propose aussi le **damier UV**, qui vérifie le dépliage : des cases carrées, de même taille partout, sans étirement. Le mode courant est rappelé en haut à gauche de la vue.

| | | |
| --- | --- | --- |
| ![Couleur de base](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m4_channel_base-view.jpg) | ![Roughness](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m4_channel_roughness-view.jpg) | ![Damier UV](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m4_checker-view.jpg) |
| Canal couleur de base | Canal roughness | Damier UV |

Les données en niveaux de gris s'affichent telles quelles (0,5 = gris moyen), et les normales en couleur.

## Vue 2D

L'onglet **Vue 2D** montre le texture set courant **à plat, dans l'espace UV** :
- la texture du canal affiché (la couleur de base en mode éclairé) dans le carré 0–1 ;
- par-dessus, le **fil de fer UV** de ses polygones.

| Geste | Effet |
| --- | --- |
| **Molette** | Zoomer sous le curseur |
| **Clic milieu** glissé | Déplacer |
| **F** (curseur sur la vue) | Recadrer le carré UV |
| **Clic gauche** glissé | Peindre directement sur les UV ([[Peinture avancée]]) |

![Vue 2D de la valise](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m4_view_2d_suitcase-view.jpg)
