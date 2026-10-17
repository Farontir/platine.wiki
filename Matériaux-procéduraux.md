Les **procéduraux** sont calculés par la carte graphique au lieu d'être peints :
- **matériaux** complets : couleur, metallic, roughness, normale, hauteur ;
- **bruits** et **motifs** en niveaux de gris, pour les masques.

Ils sont paramétrables et pilotés par une **graine**, et se répètent sans raccord visible. Comme ils sont recalculés à la résolution du texture set, ils restent nets à toute résolution.

## Panneau Bibliothèque

![La bibliothèque](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_library-library.jpg)

Chaque vignette est calculée par le procédural lui-même.

- **Double-clic sur un matériau** : il s'ajoute en calque au-dessus de la sélection, sur tous les canaux qu'il produit.
- **Double-clic sur un bruit ou un motif** : il s'ajoute au masque du calque sélectionné.

## Les matériaux

| Matériau | Paramètres |
| --- | --- |
| **Acier brossé** | Couleur, Roughness, Échelle, Brossage, Relief, Graine |
| **Cuivre** | Couleur, Roughness, Échelle, Variation, Oxydation (vert-de-gris), Relief, Graine |
| **Plastique grainé** | Couleur, Roughness, Échelle, Grain, Relief, Graine |
| **Bois** | Bois clair, Bois sombre, Roughness, Cernes, Distorsion, Relief, Graine |
| **Béton** | Couleur, Roughness, Échelle, Pores, Taches, Relief, Graine |

| | | |
| --- | --- | --- |
| ![Acier brossé](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_steel-view.jpg) | ![Cuivre](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_copper-view.jpg) | ![Bois](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_wood-view.jpg) |
| Acier brossé | Cuivre, oxydation 0,5 | Bois |

La normale de chaque matériau vient du relief de sa hauteur.

## Les bruits et motifs (pour les masques)

| Bruits | Motifs |
| --- | --- |
| Bruit de valeur, Bruit de Perlin, Bruit simplex, Bruit de Worley (cellules), fBm, Bruit en crêtes, Turbulence, Distorsion de domaine | Dégradé, Damier, Carrelage, Briques, Rayures, Cercles, Rayures aléatoires, Fibres |

**Ajouter** : clic droit sur un masque › **Ajouter un fill procédural** › le bruit ou le motif, ou double-clic dans la bibliothèque. Un **Levels** au-dessus durcit ou adoucit les taches. Voir [[Masques]].

## Paramètres

Le panneau **Propriétés** d'un calque procédural se construit à partir de ses paramètres :
- un **curseur** pour les nombres ;
- une **case** pour les interrupteurs ;
- une **liste** pour les options ;
- un **sélecteur** de couleur.

La **graine** a un bouton dé 🎲, qui en tire une nouvelle : la répartition change (où sont les taches, les nœuds du bois…), pas l'aspect général. La vue suit chaque réglage en direct, et un geste ne crée qu'une entrée d'historique.

| | |
| --- | --- |
| ![Béton, graine 4242](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_seed-view.jpg) | ![Propriétés du cuivre](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_library-props.jpg) |

## Projections

La section **Projection** dit comment le procédural est posé sur le modèle :

| Projection | Usage |
| --- | --- |
| **UV** (par défaut) | Suit le dépliage UV ; une couture UV peut se voir |
| **Triplanaire** | Trois projections planes fondues selon l'orientation de la surface : ni couture ni étirement. Le **fondu** règle la largeur des transitions entre faces |
| **Planaire** | Une projection plane, face à +Z (une étiquette, un logo) |
| **Sphérique**, **Cylindrique** | Pour les objets ronds |

L'**échelle**, la **rotation** et le **décalage** s'appliquent à toutes. En UV, une échelle entière garde le procédural sans raccord.

| | |
| --- | --- |
| ![Bois en UV](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_suitcase_uv-view.jpg) | ![Bois en triplanaire](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_suitcase_triplanar-view.jpg) |
| UV : les cernes suivent chaque îlot | Triplanaire : continu d'une face à l'autre |

## Peindre un procédural

Une brosse peut aussi déposer un matériau procédural au lieu de valeurs uniformes : voir [[Peinture avancée]].
