![Interface de Patine](https://raw.githubusercontent.com/wiki/Farontir/platine/images/interface.jpg)

**Patine** est un logiciel de texturing PBR par calques sur mesh 3D.

On importe un modèle, puis on empile des remplissages, des matériaux procéduraux et des calques de peinture, avec masques et modes de fusion, et on voit le résultat en temps réel dans un viewport PBR. Il est écrit en Rust (wgpu, egui), libre (MIT ou Apache 2.0), et fonctionne sous Windows et Linux.

Ce wiki explique chaque fonctionnalité de la version **0.1** : ce qu'elle fait, comment s'en servir pas à pas, et à quoi s'attendre.

> 🇬🇧 *This wiki is written in French. The application itself is available in English and French (menu **Langue › English**).*

## Par où commencer

1. **[[Installation]]** : télécharger et installer Patine.
2. **[[Premiers pas]]** : un tutoriel complet, de l'import d'un modèle à l'export de ses textures, en un quart d'heure.
3. **[[Raccourcis clavier|Raccourcis]]** : à garder sous la main.

## Toutes les fonctionnalités

| Page | Contenu |
| --- | --- |
| [[Interface]] | Les panneaux, leur disposition, la langue, la console, le profileur |
| [[Importer un mesh]] | Nouveau projet, formats glTF / GLB / FBX / OBJ, texture sets, erreurs d'import |
| [[Viewport]] | Caméra, environnements HDR, exposition, tone mapping, fond, ombres, fil de fer, projection |
| [[Projets et historique]] | Annuler et rétablir, historique, enregistrer, ouvrir, enregistrement automatique, récupération |
| [[Texture sets et canaux]] | Canaux PBR, valeurs par défaut, résolution, modes d'affichage, damier UV, vue 2D |
| [[Calques]] | Remplissages, dossiers, 25 modes de fusion, opacité par canal |
| [[Masques]] | Masques noirs ou blancs, remplissage, niveaux, inversion, affichage du masque |
| [[Matériaux procéduraux]] | Bibliothèque, matériaux, bruits et motifs, paramètres, graine, projections |
| [[Peinture]] | Calques de peinture, brosse, gomme, alphas, peinture de masques |
| [[Peinture avancée]] | Tablette graphique, courbes de pression, dynamique, presets, symétrie, ligne droite, pipette, vue 2D, relief |
| [[Résolution et export]] | Changer de résolution sans perte, exporter les canaux, caches de peinture |
| [[Ligne de commande]] | `patine_app` et `patine_cli` : options, export des canaux, mesures |
| [[Dépannage]] | Questions fréquentes, problèmes connus, où trouver les fichiers |
| [[Développement]] | Compiler depuis les sources, tests, architecture, contribuer |

## Où en est le projet

La version 0.1.0 est une **préversion**. Le plan de développement compte 18 jalons, et les 11 premiers (M0 à M10) sont faits.

| Disponible | À venir |
| --- | --- |
| Import, viewport PBR, projets et historique | Baker (normales, occlusion ambiante…) |
| Calques, masques, matériaux procéduraux | Générateurs et *smart masks* |
| Peinture (tablette, symétrie, presets…) | Remplissage par polygone et ID map |
| Indépendance de résolution | Filtres, *smart materials* |
| Export des canaux en PNG (ligne de commande) | Export par preset (Unreal, Unity, Godot, glTF) |

Les notes de chaque version sont sur la page [Releases](https://github.com/Farontir/platine/releases).
