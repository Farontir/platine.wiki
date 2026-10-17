Chaque texture set a sa **pile de calques**. Pour chaque canal :
1. la pile part de la valeur par défaut du canal ;
2. chaque calque visible s'y mêle, du bas vers le haut, avec son **mode de fusion** et son **opacité pour ce canal**.

## Types de calques

| Calque | Contenu |
| --- | --- |
| **Fill** (remplissage) | Une valeur uniforme par canal |
| **Matériau procédural** | Un matériau calculé : bois, cuivre… ([[Matériaux procéduraux]]) |
| **Peinture** | Des traits de pinceau ([[Peinture]]) |
| **Dossier** | Un groupe de calques, avec sa propre opacité et son mode |

Chaque calque peut avoir un [[masque|Masques]].

## Panneau Calques

Les calques du texture set courant s'affichent **du haut vers le bas** : le calque du haut est par-dessus tous les autres.

| Action | Comment |
| --- | --- |
| Ajouter un remplissage, un dossier, un calque de peinture | Boutons **Fill**, **Dossier**, **Peinture** (au-dessus de la sélection) |
| Ajouter un matériau procédural | Double-clic dans la [[Bibliothèque|Matériaux procéduraux]] |
| Supprimer | Corbeille, ou **Suppr** |
| Masquer, afficher | L'**œil** |
| Renommer | Double-clic sur le nom |
| Réordonner | Glisser-déposer, y compris dans et hors des dossiers |
| Grouper dans un nouveau dossier | **Ctrl+G** |
| Replier un dossier | Sa flèche |
| Ajouter un masque | Clic droit sur le calque |

La ligne du haut du panneau choisit le **canal courant**, et donne pour le calque sélectionné son **mode** et son **opacité** sur ce canal.

| | |
| --- | --- |
| ![Pile vide](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_empty-layers.jpg) | ![Deux fills dans un dossier, un fill en Produit au-dessus](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_stack-layers.jpg) |

Chaque opération est une entrée de l'[[Historique|Projets et historique]], et Ctrl+Z la défait.

## Propriétés d'un remplissage

Sélectionnez un fill : le panneau **Propriétés** donne, pour **chaque canal** du texture set :
- une **case** d'activation : un canal décoché ne contribue pas, et ce qui est dessous reste visible ;
- sa **valeur** : une couleur, un curseur, ou l'inclinaison x, y pour la normale ;
- son **mode de fusion** et son **opacité**.

| | |
| --- | --- |
| ![Un fill rouge sur la lanterne](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_fill-view.jpg) | ![Ses propriétés](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_fill-props.jpg) |

Un nouveau fill reprend les valeurs par défaut du texture set : le rendu ne change qu'une fois réglé.

### Tutoriel : un métal peint et usé

1. Fill n° 1 : couleur gris clair, metallic 1, roughness 0,3. C'est le métal.
2. Fill n° 2 au-dessus : couleur bleu foncé, metallic 0, roughness 0,6. C'est la peinture.
3. Clic droit sur le fill n° 2 › **Ajouter un masque blanc**, puis **Ajouter un fill procédural** › **Rayures aléatoires** dans le masque, et une **Inversion** au-dessus. La peinture s'écaille là où sont les rayures, et le métal apparaît.
4. Sélectionnez le fill n° 2, puis Ctrl+G : il passe dans un nouveau dossier. Glissez le fill n° 1 dans ce dossier : les deux sont groupés, et l'opacité du dossier les atténue d'un coup.

## Modes de fusion

Chaque calque se mêle à ce qui est dessous selon `résultat = mélange(dessous, mode(dessous, calque), opacité)`.

| Famille | Modes |
| --- | --- |
| Courants | **Normal**, **Remplacer**, **Produit** (assombrit), **Superposition écran** (éclaircit), **Incrustation** (renforce le contraste), **Lumière tamisée**, **Lumière crue**, **Diviser** |
| Arithmétiques | **Addition**, **Densité linéaire +**, **Soustraction**, **Différence**, **Exclusion** |
| Sélection | **Obscurcir** (le plus sombre), **Éclaircir** (le plus clair), **Densité couleur −**, **Densité couleur +** |
| Composantes | **Teinte**, **Saturation**, **Couleur**, **Luminosité** |
| Normale | **Combiner les normales** (par défaut sur la normale : les reliefs s'additionnent proprement), **Détail de normale** |
| Spéciaux | **Désactivé** (le calque est ignoré pour ce canal), **Transparent** (*passthrough*, pour les dossiers) |

Un fill cuivre, avec au-dessus un fill bleu dans le mode indiqué :

| | | | |
| --- | --- | --- | --- |
| ![Normal](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_mode_normal-view.jpg) | ![Produit](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_mode_multiply-view.jpg) | ![Superposition écran](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_mode_screen-view.jpg) | ![Incrustation](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m5_mode_overlay-view.jpg) |
| Normal, 50 % | Produit | Superposition écran | Incrustation |

Le mode et l'opacité se règlent **par canal** : un calque de saleté peut assombrir la couleur en **Produit** tout en remplaçant la roughness en **Normal**.

## Dossiers

Un dossier compose ses enfants par-dessus ce qui est dessous, puis mêle le résultat avec son opacité et son mode, par canal :
- **à 50 %**, tout le groupe s'atténue ;
- **à 100 %** ou en **Transparent**, c'est comme si ses enfants étaient posés directement ;
- **Désactivé**, ou l'œil, retire tout le groupe.

Un masque sur un dossier masque tout le groupe.
