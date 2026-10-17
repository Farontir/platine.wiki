## La peinture ne dépend pas de la résolution

Les calques de Patine ne contiennent pas d'images, mais leur **recette** :
- un remplissage : une valeur ;
- un procédural : ses paramètres ;
- un calque de peinture : ses traits.

Changer la résolution d'un texture set **recalcule tout à la nouvelle taille** : la peinture en 4K est aussi nette que si elle avait été peinte en 4K, et revenir à la résolution de départ redonne **exactement** l'original.

![Le même trait en 1024², puis en 4096²](https://raw.githubusercontent.com/wiki/Farontir/platine/images/resolution-1k-4k.jpg)

## Changer de résolution

1. Panneau **Texture sets**, colonne **Résolution** : choisissez de 512 à 8192.
2. Les traits sont rejoués, puis la vue se met à jour.
3. **Ctrl+Z** ramène la résolution précédente.

**Conseil** : travaillez en 1K ou 2K, c'est plus fluide, et passez en 4K pour vérifier ou exporter.

Le rejeu se fait par petits lots : même en 8K, la carte graphique n'est jamais bloquée longtemps. Ordre de grandeur sur une RTX 3080 Ti, pour 4 calques et 100 traits :

| Résolution | Rejeu | Mémoire graphique |
| --- | --- | --- |
| 1024² | 0,16 s | 117 Mo |
| 4096² | 0,33 s | 1,9 Go |
| 8192² | 0,95 s | 7,5 Go |

En **8K**, un calque peint occupe 768 Mo : un projet riche en calques peints peut dépasser la mémoire de la carte. Patine ne prévient pas encore avant le changement de résolution ; restez en 4K si votre carte a moins de 12 Go.

## Exporter les canaux

L'export par preset de moteur (Unreal, Unity, Godot, glTF) arrivera dans une prochaine version. En attendant, l'outil en ligne de commande écrit **chaque canal en PNG 16 bits** :

```bash
patine_cli channels projet.patine --out textures
```

| Option | Effet |
| --- | --- |
| `--out DOSSIER` | Où écrire (créé s'il n'existe pas) |
| `--resolution N` | Résolution d'export (512 à 8192) ; par défaut, celle de travail de chaque texture set |
| `--set NOM` | Un seul texture set |
| `--software` | Calcul sur le processeur (adaptateur logiciel), sans carte graphique ; plus lent |

Les fichiers sont nommés `<texture set>_<canal>.png`, par exemple `LeatherPartsMat_base-color.png` ou `LeatherPartsMat_roughness.png`. Le contenu de chaque fichier :

| Canal | Contenu |
| --- | --- |
| Couleur de base, émissif | sRGB, prêt pour un moteur |
| Normale | Vecteur ramené de [−1, 1] à [0, 1], tel qu'il est stocké dans le projet (sans conversion de convention : ce sera le rôle des presets d'export) |
| Hauteur | Ramenée de [−1, 1] à [0, 1] (0,5 = à plat) |
| Les autres (metallic, roughness…) | Linéaires, en niveaux de gris |

**La résolution d'export ne dépend pas de la résolution de travail** : `--resolution 4096` sur un projet travaillé en 1K recalcule tout, peinture comprise, nettement en 4K. Le projet n'est pas modifié.

## Caches de peinture

À l'ouverture d'un projet, les traits de peinture sont rejoués. Pour un projet longuement peint (des milliers de traits), cela peut prendre quelques secondes.

Pour l'éviter, **Enregistrer** joint au fichier un **cache** par calque peint : les zones peintes, au pixel près. À l'ouverture, un cache qui correspond encore aux traits (même résolution, mêmes traits, même version de Patine) est chargé directement ; sinon, les traits sont rejoués, sans perte.

| Projet 4K, 30 calques dont 10 peints | Ouverture sans caches | Avec caches |
| --- | --- | --- |
| 200 traits | 0,8 s | 1,4 s |
| 2 000 traits | 5,6 s | 1,0 s |

- **Fichier › Enregistrer les caches de peinture**, coché par défaut, les désactive : le fichier est plus petit (quelques dizaines de Mo de moins), et l'ouverture rejoue les traits.
- L'enregistrement automatique n'écrit pas de caches.
- À l'ouverture, la console indique les calques chargés depuis un cache et le nombre de traits rejoués.

Le cache est une copie de travail. Le projet reste défini par ses traits : un fichier sans cache, ou d'une autre version de Patine, s'ouvre toujours, à l'identique.
