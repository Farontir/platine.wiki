Un projet Patine part d'un **mesh** : le modèle 3D à texturer.

## Formats acceptés

| Format | Extensions | Remarques |
| --- | --- | --- |
| glTF 2.0 | `.gltf` (+ `.bin`), `.glb` | Le `.bin` externe doit être à côté du `.gltf` |
| FBX | `.fbx` | Lu sans SDK propriétaire ; plusieurs objets, plusieurs matériaux |
| Wavefront OBJ | `.obj` (+ `.mtl`) | Les matériaux viennent du `.mtl` |

Le mesh **doit avoir des coordonnées UV** : c'est sur elles que les textures sont posées. Les polygones de plus de trois côtés, même concaves, sont triangulés à l'import. Le [[fil de fer|Viewport]] montre toujours les polygones d'origine.

## Créer un projet

1. **Fichier › Nouveau projet…** (Ctrl+N).
2. **Parcourir…** ouvre le sélecteur de fichiers, filtré sur les formats acceptés.
3. Choisissez :
   - la **résolution** des texture sets (512 à 8192, 2048 par défaut), modifiable ensuite ;
   - la **convention de normal map** : **OpenGL (Y+)** (Blender, Godot, Unity) ou **DirectX (Y−)** (Unreal).
4. **Créer**.

![Le dialogue Nouveau projet](https://raw.githubusercontent.com/wiki/Farontir/platine/images/new_project_dialog-dialog.jpg)

L'import tourne en arrière-plan : l'interface reste utilisable, même pour un mesh d'un million de triangles. La console détaille chaque étape : lecture, nettoyage, normales, tangentes, soudure.

On peut aussi ouvrir un mesh au lancement :

```bash
patine_app modele.fbx
```

## Un texture set par matériau

Chaque **matériau** du mesh devient un **texture set** : un ensemble de textures (couleur de base, roughness…) avec sa propre pile de calques et sa propre résolution. Le panneau **Texture sets** donne :
- le nom du mesh, son nombre de triangles et de sommets ;
- une ligne par texture set, avec sa résolution et son nombre de triangles.

![Le casque d'aviateur : 6 texture sets](https://raw.githubusercontent.com/wiki/Farontir/platine/images/helmet_texture_sets-panel.jpg)

Un mesh sans matériau donne un seul texture set. Pour peindre séparément deux parties d'un modèle, donnez-leur deux matériaux dans votre logiciel de modélisation.

## Erreurs d'import

Un mesh invalide n'est jamais importé à moitié : le dialogue reste ouvert et explique le problème, dans la langue de l'interface.

![Objet sans UV](https://raw.githubusercontent.com/wiki/Farontir/platine/images/error_missing_uvs-dialog.jpg)

| Message | Que faire |
| --- | --- |
| Un objet n'a pas de coordonnées UV | Déplier cet objet (UV unwrap) dans votre logiciel de modélisation, puis réexporter |
| Format non pris en charge | Exporter en glTF, FBX ou OBJ |
| Fichier illisible ou incomplet | Vérifier qu'il s'ouvre dans un autre logiciel ; pour un `.gltf`, que son `.bin` est présent |

Des UV hors du carré 0–1 (UDIM) sont signalées dans la console : les tuiles UDIM ne sont pas encore prises en charge.

## Inspecter un mesh sans l'ouvrir

```bash
patine_cli inspect modele.fbx
```

Cette commande affiche :
- le nombre de triangles, de sommets, d'objets, de pièces et d'îlots UV ;
- les matériaux ;
- le rapport de nettoyage et la durée de chaque étape.

Voir [[Ligne de commande]].
