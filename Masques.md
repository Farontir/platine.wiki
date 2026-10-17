Un **masque** limite l'effet d'un calque. C'est une image en niveaux de gris, à la résolution du texture set :
- là où il est **blanc**, le calque agit pleinement ;
- là où il est **noir**, il n'agit pas ;
- entre les deux, il agit en partie.

Le masque multiplie l'opacité de chaque canal du calque. Sur un dossier, il masque tout le groupe.

## Ajouter un masque

**Clic droit** sur un calque :
- **Ajouter un masque noir** : le calque disparaît, on révélera ensuite ce qu'on veut ;
- **Ajouter un masque blanc** : rien ne change, on cachera ensuite ce qu'on veut.

Le masque s'affiche sous son calque. Un clic le sélectionne, et le panneau **Propriétés** permet de changer sa valeur de départ. **Clic droit › Supprimer le masque** le retire.

| | |
| --- | --- |
| ![Masque noir : le fill rouge disparaît](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m6_black-view.jpg) | ![Le masque sous son calque](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m6_black-layers.jpg) |

## Effets de masque

Un masque part de son noir ou de son blanc, puis applique une **pile d'effets** du bas vers le haut. Chaque effet a son œil, son mode de fusion et son opacité.

| Effet | Ce qu'il fait |
| --- | --- |
| **Fill** | Une valeur de gris uniforme |
| **Fill procédural** | Un bruit ou un motif ([[Matériaux procéduraux]]) |
| **Peinture** | Des traits de pinceau en gris ([[Peinture]]) |
| **Levels** (niveaux) | Remappe le masque du dessous : noir et blanc d'entrée, gamma, noir et blanc de sortie |
| **Inversion** | 1 − le masque du dessous |

**Ajouter un effet** : clic droit sur la ligne **Masque**, ou sur un effet. L'effet s'ajoute au-dessus de celui sur lequel on a cliqué, sinon en haut du masque.

**Réordonner** : glisser-déposer. Un effet lâché sur un autre se place au-dessus de lui ; lâché sur la ligne Masque, il passe en haut.

**Supprimer** : **Suppr** sur l'effet sélectionné.

| | |
| --- | --- |
| ![Fill de masque à 60 %](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m6_fill-view.jpg) | ![Propriétés du levels et sa courbe](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m6_levels-props.jpg) |
| Un fill de masque à 60 % : le rouge se mêle au cuir | Le levels et sa courbe |

## Voir le masque

**M** (ou **Affichage › Masque du calque sélectionné**) montre le masque du calque sélectionné en niveaux de gris, dans la vue 3D comme dans la vue 2D :
- les autres texture sets s'affichent en noir ;
- un calque sans masque s'affiche en blanc ;
- le nom du calque est rappelé en haut à gauche.

**M** encore revient au rendu éclairé.

| | |
| --- | --- |
| ![Fill rouge masqué par un bruit](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_mask-view.jpg) | ![Le même masque, touche M](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_mask_view-view.jpg) |

## Tutoriel : de la rouille dans les creux… ou presque

Sans baker (prévu dans une prochaine version), les masques ne connaissent pas encore la forme du modèle. On peut pourtant composer un effet d'usure convaincant :

1. Posez un **Cuivre** ([[Matériaux procéduraux]]), puis au-dessus un **Fill** couleur rouille, roughness 0,9.
2. Clic droit sur le fill › **Ajouter un masque noir**.
3. Clic droit sur le masque › **Ajouter un fill procédural** › **fBm** : la rouille apparaît par nappes.
4. Ajoutez un **Levels** au-dessus et rapprochez le noir et le blanc d'entrée, par exemple 0,45 et 0,6 : les nappes ont maintenant des bords nets.
5. Ajoutez une **Peinture** de masque, puis peignez en blanc là où vous voulez plus de rouille, et en noir (valeur 0 dans la brosse, ou la gomme) là où vous n'en voulez pas.
6. **M** pour vérifier le masque.

Chaque réglage est une entrée d'historique, et un geste de curseur n'en crée qu'une.
