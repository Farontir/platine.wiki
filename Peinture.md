La peinture dépose un **matériau complet** (couleur, roughness, metallic, hauteur…) directement sur le modèle, d'un même geste.

Un calque de peinture ne stocke **pas de pixels**, mais ses **traits** : la brosse, la caméra et la suite des points du trait. Les rejouer redonne exactement ce qui a été peint, à n'importe quelle résolution : voir [[Résolution et export]].

## Peindre

1. Bouton **Peinture** du panneau Calques (ou **Peinture › Nouveau calque de peinture**) : un calque de peinture s'ajoute au-dessus de la sélection et se sélectionne.
2. **Clic gauche glissé** dans la vue 3D : on peint. Alt garde la navigation de la caméra.
3. **Ctrl+Z** annule le dernier trait, instantanément.

Le trait est projeté depuis la caméra sur la surface :
- il passe d'une face à l'autre **sans trou aux coutures UV** ;
- il ne touche pas l'arrière du modèle ;
- il ne déborde pas sur un autre texture set.

Le curseur est un cercle posé sur la surface, à la taille de la brosse ; il est gris quand la sélection ne peut pas être peinte.

| | |
| --- | --- |
| ![Deux traits sur la valise](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_stroke-view.jpg) | ![Le curseur sur la surface](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_cursor-view.jpg) |

On peut peindre :
- un **calque de peinture** ;
- un **effet de peinture d'un masque** (voir plus bas).

Ailleurs, un message rappelle quoi sélectionner.

## La brosse

Le panneau **Propriétés** montre la **Brosse** quand un calque de peinture est sélectionné.

![La brosse dans les Propriétés](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m9_panel-panel.jpg)

| Réglage | Effet |
| --- | --- |
| **Brosse / Gomme / Pipette** | L'outil (B, E, I) |
| **Preset** | Une brosse toute réglée ([[Peinture avancée]]) |
| **Taille** (px) | Diamètre, en pixels d'écran : **[** et **]** |
| **Flux** | Peinture déposée par empreinte : un flux faible construit la couleur progressivement |
| **Opacité** | Maximum qu'un trait peut atteindre, même en repassant dans ce trait ; un nouveau trait s'ajoute par-dessus |
| **Dureté** | Netteté du bord : **Maj+[** et **Maj+]** |
| **Espacement** | Distance entre deux empreintes (*dabs*), en fraction de la taille |
| **Angle** | Rotation de l'empreinte |
| **Lissage** (px) | « Fil » entre le curseur et la brosse : trace des courbes plus douces |
| **Alpha** | Forme de l'empreinte : Rond, Carré, Éclaboussure, Grain, Biseau |
| **Dynamique**, **Symétrie** | Voir [[Peinture avancée]] |
| **Matériau** | Les canaux peints et leurs valeurs, ou un matériau procédural |

### Canaux peints

Chaque canal du calque a :
- une **case** : seuls les canaux cochés sont peints ;
- sa **valeur** : couleur ou curseur.

Par défaut, la couleur de base et la roughness sont peintes ensemble. Cochez **Metallic** pour peindre du métal, ou **Hauteur** pour creuser et bomber la surface.

| | |
| --- | --- |
| ![Alpha Éclaboussure](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_alpha-view.jpg) | ![La roughness peinte en même temps](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_roughness-view.jpg) |
| Alpha Éclaboussure, espacement 0,6 | La roughness peinte en même temps (canal isolé, F1) |

## La gomme

La **gomme** (E) retire la peinture des canaux cochés : les calques du dessous réapparaissent. Elle utilise la même taille, la même dureté et le même alpha que la brosse.

![Un trait de gomme coupe la bande](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_eraser-view.jpg)

## Peindre un masque

Pour révéler un calque à la main, là où on veut :

1. Clic droit sur le calque › **Ajouter un masque noir** : le calque disparaît.
2. Clic droit sur le masque › **Ajouter de la peinture**, puis sélectionnez cet effet.
3. Peignez : la brosse peint le masque en gris, blanc par défaut (réglage **Valeur peinte dans le masque**). Le calque apparaît sous les traits.
4. **M** montre le masque ; la gomme retire des traits.

| | |
| --- | --- |
| ![Fill bleu révélé par la peinture du masque](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_mask-view.jpg) | ![Le masque peint (M)](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_mask_view-view.jpg) |

C'est la façon la plus souple de travailler : le calque garde son matériau (un procédural, par exemple), et le masque peint décide où il se montre.

## Annuler, enregistrer

- Chaque trait est une entrée d'historique. **Annuler** remet en place les zones que le trait avait touchées, instantanément ; **Rétablir** rejoue ce seul trait.
- À l'enregistrement, les traits partent dans le fichier. À l'ouverture, ils sont rejoués, ou chargés depuis le cache de peinture.

## Conseils

- **Taille en pixels d'écran** : zoomez pour peindre fin, dézoomez pour couvrir large.
- **Flux bas, opacité haute** : la couleur monte en repassant, comme à l'aérographe.
- **Opacité basse** : chaque trait reste un voile, qui ne dépasse pas cette valeur même en repassant ; un nouveau trait vient s'y ajouter.
- Un **calque par idée** (saleté, rayures, peinture écaillée) : chacun garde son mode, son opacité et son masque.
