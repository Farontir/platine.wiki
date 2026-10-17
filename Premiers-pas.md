Ce tutoriel prend un quart d'heure et fait le tour des bases : importer un modèle, l'habiller de matériaux, les masquer, peindre dessus, enregistrer, puis exporter les textures. Chaque étape renvoie à la page qui la détaille.

## 0. Un modèle pour s'exercer

N'importe quel mesh avec des UV convient. Pour suivre à l'identique, prenez la **Vintage Suitcase** de Poly Haven, sous licence CC0 : <https://polyhaven.com/a/vintage_suitcase>. Téléchargez le format **FBX**, en 1K.

## 1. Créer le projet

1. Lancez Patine, puis **Fichier › Nouveau projet…** (Ctrl+N).
2. **Parcourir…** : choisissez `vintage_suitcase_1k.fbx`.
3. Gardez la résolution proposée (2048 × 2048) et la convention de normal map **OpenGL (Y+)**, puis **Créer**.

![Le dialogue Nouveau projet](https://raw.githubusercontent.com/wiki/Farontir/platine/images/new_project_dialog-dialog.jpg)

La valise apparaît, cadrée. Le panneau **Texture sets** (en haut à droite) liste ses deux matériaux : chacun est un *texture set*, avec ses propres textures.

➜ Détails : [[Importer un mesh]], [[Texture sets et canaux]].

## 2. Regarder autour

- **Alt + clic gauche glissé** : tourner autour du modèle.
- **Alt + clic milieu glissé** : déplacer la vue.
- **Molette** : zoomer.
- **F** : recadrer.

Dans **Paramètres d'affichage** (en bas à droite), essayez un autre environnement, l'exposition et le fond.

➜ Détails : [[Viewport]].

## 3. Poser un matériau procédural

1. Dans **Texture sets**, cliquez le premier texture set de la valise : il devient le texture set courant.
2. Dans le panneau **Bibliothèque** (en bas), **double-cliquez sur Bois**.

Un calque « Bois » apparaît dans le panneau **Calques**, et la valise prend l'aspect du bois. Cliquez le calque : le panneau **Propriétés** montre ses paramètres (nombre de cernes, couleurs…) et sa projection. Passez la projection de **UV** à **Triplanaire** : le bois devient continu d'une face à l'autre.

![Bois en projection triplanaire](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_suitcase_triplanar-view.jpg)

➜ Détails : [[Matériaux procéduraux]].

## 4. Ajouter une couche et la masquer

1. Avec le calque Bois sélectionné, cliquez **Fill** dans le panneau **Calques** : un calque de remplissage s'ajoute au-dessus.
2. Dans **Propriétés**, donnez-lui une couleur de base rouge.
3. **Clic droit** sur ce calque › **Ajouter un masque noir** : le rouge disparaît, car le masque noir le cache entièrement.
4. **Clic droit** sur la ligne **Masque** › **Ajouter un fill procédural** › **Bruit de Perlin** : le rouge revient par taches, là où le bruit est clair.
5. Appuyez sur **M** pour voir le masque en niveaux de gris, puis encore sur **M** pour revenir.

![Fill rouge masqué par un bruit de Perlin](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m7_mask-view.jpg)

➜ Détails : [[Calques]], [[Masques]].

## 5. Peindre

1. Cliquez **Peinture** dans le panneau **Calques** : un calque de peinture s'ajoute et se sélectionne.
2. Le panneau **Propriétés** montre la **Brosse**. Choisissez une couleur de base, puis réglez la taille avec **[** et **]**.
3. **Peignez au clic gauche** sur la valise. Le trait passe d'une face à l'autre sans couture visible. Ctrl+Z annule un trait.
4. Essayez le preset **Craie** (liste *Preset*), un **alpha** (Grain, Éclaboussure…), puis la gomme (**E**) et de nouveau la brosse (**B**).

![Deux traits peints](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m8_stroke-view.jpg)

Avec une tablette graphique, la pression module la taille du trait. Avec **L**, ce que vous peignez d'un côté se répète de l'autre (symétrie).

➜ Détails : [[Peinture]], [[Peinture avancée]].

## 6. Enregistrer

**Fichier › Enregistrer** (Ctrl+S) : choisissez un nom. Le projet `.patine` contient tout : le modèle, les calques, les traits de peinture et les HDRI chargées. Le titre de la fenêtre perd son `*`.

Le panneau **Historique** liste chaque opération : un clic sur une ligne revient à cet état.

➜ Détails : [[Projets et historique]].

## 7. Exporter les textures

L'export par preset de moteur arrive dans une prochaine version. En attendant, l'outil en ligne de commande écrit chaque canal en PNG :

```bash
patine_cli channels valise.patine --out textures --resolution 2048
```

Sous Windows, `patine_cli.exe` est dans le dossier d'installation. Le dossier `textures` reçoit un PNG 16 bits par canal et par texture set, comme `vintage_suitcase_01_base-color.png`. La résolution d'export peut différer de la résolution de travail : la peinture est recalculée nette à la taille demandée.

➜ Détails : [[Résolution et export]], [[Ligne de commande]].

## Et ensuite ?

- Les [[raccourcis clavier|Raccourcis]].
- La [[symétrie, la tablette et les presets|Peinture avancée]].
- Changer la résolution d'un texture set sans perte : [[Résolution et export]].
