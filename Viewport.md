La **Vue 3D** rend le modèle comme un moteur de jeu le ferait :
- un modèle physique métal / rugosité (GGX) ;
- un éclairage par image d'environnement (HDRI) ;
- des ombres, un antialiasing MSAA 4x et un tone mapping réglable.

Ce que l'on voit est ce que l'on obtiendra dans Unreal, Unity, Godot ou Blender, à la convention de normal map près.

## Caméra

| Geste | Effet |
| --- | --- |
| **Alt + clic gauche** glissé | Tourner autour du modèle |
| **Alt + clic milieu** glissé | Déplacer la vue (panoramique) |
| **Alt + clic droit** glissé, ou **molette** | Zoomer |
| **Maj + clic droit** glissé | Tourner l'environnement |
| **F** | Recadrer le modèle entier |

Sans Alt, le clic gauche est réservé à la [[Peinture]]. Le zoom ne traverse jamais le modèle.

## Paramètres d'affichage

Le panneau **Paramètres d'affichage** regroupe tous les réglages du rendu, que la vue suit en direct.

![Le panneau Paramètres d'affichage](https://raw.githubusercontent.com/wiki/Farontir/platine/images/display_panel-panel.jpg)

### Environnement

L'environnement éclaire le modèle (lumière diffuse et reflets) et peut servir de fond. La liste propose :
- **Studio (généré)** : un studio doux, calculé par Patine, utilisé par défaut ;
- deux HDRI livrées, toutes deux de Poly Haven (CC0) : **studio_small_08**, un studio photo, et **kloofendal_48d_partly_cloudy**, un ciel nuageux.

**Charger une HDRI…** accepte vos fichiers `.hdr` (Radiance) et `.exr` (OpenEXR) : [Poly Haven](https://polyhaven.com/hdris) en propose des centaines, en CC0. Une HDRI chargée est **copiée dans le projet** : il reste complet si on le déplace.

| | |
| --- | --- |
| ![Studio généré](https://raw.githubusercontent.com/wiki/Farontir/platine/images/env_studio_generated-view.jpg) | ![Ciel nuageux](https://raw.githubusercontent.com/wiki/Farontir/platine/images/env_kloofendal-view.jpg) |
| Studio (généré) | kloofendal_48d_partly_cloudy |
| ![Studio photo chargé](https://raw.githubusercontent.com/wiki/Farontir/platine/images/env_photostudio-view.jpg) | ![Soleil de midi en EXR](https://raw.githubusercontent.com/wiki/Farontir/platine/images/env_noon_exr-view.jpg) |
| brown_photostudio_02.hdr | qwantani_noon_puresky.exr |

### Rotation et exposition

- **Rotation** tourne l'environnement autour de l'axe vertical : la lumière, les reflets et le fond tournent ensemble. Le geste Maj + clic droit dans la vue fait de même.
- **Exposition** (en EV) multiplie la lumière avant le tone mapping : +1 EV double la luminosité, −1 EV la divise par deux.

| | |
| --- | --- |
| ![Exposition −2 EV](https://raw.githubusercontent.com/wiki/Farontir/platine/images/exposure_minus2-view.jpg) | ![Exposition +2 EV](https://raw.githubusercontent.com/wiki/Farontir/platine/images/exposure_plus2-view.jpg) |
| −2 EV | +2 EV |

L'environnement, sa rotation et l'exposition sont **enregistrés dans le projet** et annulables. Les autres réglages de cette page sont des préférences d'affichage.

### Tone mapping

La lumière calculée n'a pas de limite, contrairement à un écran. Le tone mapping la ramène aux couleurs affichables, et les opérateurs diffèrent surtout dans les hautes lumières :

| Opérateur | Caractère |
| --- | --- |
| **AgX** (par défaut) | Les hautes lumières tendent vers le blanc, les teintes sont préservées |
| **ACES** | Plus contrasté et plus saturé |
| **PBR Neutral** | Couleurs de base fidèles : utile pour juger une couleur |
| **Linéaire** | Simple écrêtage : les hautes lumières saturent en aplats |

| | |
| --- | --- |
| ![AgX](https://raw.githubusercontent.com/wiki/Farontir/platine/images/tonemap_agx-view.jpg) | ![Linéaire](https://raw.githubusercontent.com/wiki/Farontir/platine/images/tonemap_linear-view.jpg) |
| AgX | Linéaire |

### Fond

Le fond est soit l'**environnement**, plus ou moins flou (curseur **Flou**), soit une **couleur unie**. Il ne change pas l'éclairage.

### Ombres

La lumière principale de l'HDRI (le soleil, ou la source la plus forte) est trouvée automatiquement et projette des ombres. **Affichage › Ombres** les active ou les coupe.

| | |
| --- | --- |
| ![Ombres activées](https://raw.githubusercontent.com/wiki/Farontir/platine/images/shadows_on-view.jpg) | ![Ombres désactivées](https://raw.githubusercontent.com/wiki/Farontir/platine/images/shadows_off-view.jpg) |
| Avec ombres | Sans ombres |

### Fil de fer

**Affichage › Fil de fer** superpose les arêtes des **polygones d'origine** : un quad apparaît comme un quad, un n-gone comme un n-gone, sans les diagonales de la triangulation.

![Fil de fer sur la valise](https://raw.githubusercontent.com/wiki/Farontir/platine/images/wireframe-view.jpg)

### Projection

- **Perspective**, avec un **champ de vision** réglable.
- **Orthographique** (**Affichage › Orthographique**) : les lignes parallèles le restent, pratique pour vérifier des alignements.

### Mode d'affichage

Au lieu du matériau éclairé, la vue peut montrer :
- un **canal isolé** (F1, puis C pour passer au canal suivant) ;
- le **damier UV** ;
- le **masque** du calque sélectionné (M).

Voir [[Texture sets et canaux]] et [[Masques]].

## Survol

Sous le curseur, la barre d'état indique le triangle, le polygone d'origine et l'objet survolés : pratique pour identifier une pièce.

![Barre d'état au survol](https://raw.githubusercontent.com/wiki/Farontir/platine/images/picking_hover-status.jpg)

## Performances

Sur une RTX 3080 Ti, la vue rend un modèle de 500 000 triangles avec des textures 4K, en 1920 × 1080, à environ 2 800 images par seconde. La commande `patine_cli bench viewport` mesure votre machine (voir [[Ligne de commande]]).
