Patine est livré avec deux exécutables :
- **`patine_app`** : l'application, avec des options de lancement ;
- **`patine_cli`** : un outil sans interface, pour inspecter, exporter et mesurer.

Sous Windows, ils sont dans le dossier d'installation, par défaut `%LOCALAPPDATA%\Programs\Patine` pour une installation pour vous seul. Ajoutez ce dossier à votre `PATH` pour les lancer de partout.

## patine_app

```bash
patine_app [mesh ou projet.patine] [options]
```

Le premier argument ouvre un mesh (nouveau projet) ou un projet `.patine`. Les options servent surtout aux tests et aux captures d'écran ; `patine_app --help` les liste toutes.

| Option | Effet |
| --- | --- |
| `--language fr\|en` | Langue de l'interface |
| `--window LxH` | Taille de la fenêtre |
| `--gpu auto\|vulkan\|dx12\|software` | API graphique (`auto` par défaut : Vulkan ou DirectX 12), ou rendu logiciel, lent mais indépendant du pilote. Voir [[Dépannage]] |
| `--tab PANNEAU` | Met un panneau au premier plan : `viewport-3d`, `view-2d`, `texture-sets`, `layers`, `properties`, `library`, `display`, `history`, `console` |
| `--hdri CHEMIN\|studio` | Environnement |
| `--rotation DEG`, `--exposure EV` | Rotation de l'environnement, exposition |
| `--tonemap agx\|aces\|neutral\|linear` | Tone mapping |
| `--background env:FLOU\|solid:R,V,B` | Fond |
| `--wireframe`, `--no-shadows`, `--ortho`, `--fov DEG` | Fil de fer, ombres, projection |
| `--orbit LACET,TANGAGE`, `--zoom FACTEUR` | Point de vue, après le cadrage |
| `--display lit\|checker\|mask\|channel:ID` | Mode d'affichage |
| `--texture-set N` | Texture set courant |
| `--autosave-interval SECONDES` | Intervalle de l'enregistrement automatique (300 par défaut) |
| `--capture IMAGE.png`, `--capture-frames N` | Enregistre la fenêtre en PNG après quelques images, puis quitte |

Pour automatiser des captures, `--edit`, `--brush`, `--stroke`, `--preset` et `--symmetry` appliquent des commandes et peignent des traits au lancement. Le dépôt s'en sert pour produire ses tutoriels de façon reproductible (`scripts/manual_tests/capture_tutorial.py`).

## patine_cli

### inspect : décrire un mesh

```bash
patine_cli inspect modele.fbx
```

Affiche :
- les triangles, sommets, objets, pièces et îlots UV ;
- les matériaux ;
- le rapport de nettoyage de l'import et la durée de chaque étape.

`--allow-missing-uvs` accepte un mesh sans UV.

### channels : exporter les canaux

```bash
patine_cli channels projet.patine --out textures --resolution 4096
```

Un PNG 16 bits par canal et par texture set, à la résolution voulue. Voir [[Résolution et export]].

### bench : mesurer les performances

| Commande | Mesure |
| --- | --- |
| `patine_cli bench viewport` | Images par seconde de la vue 3D (500 000 triangles, textures 4K) |
| `patine_cli bench project <mesh>` | Import, enregistrement et ouverture d'un projet |
| `patine_cli bench compositor [--masks]` | Recalcul d'une pile de 30 calques 4K après une modification |
| `patine_cli bench procedural [--material ID] [--triplanar]` | Réglage d'un paramètre de matériau procédural |
| `patine_cli bench paint [--symmetry N] [--mirror] [--preset NOM]` | Latence d'une empreinte de pinceau |
| `patine_cli bench resolution` | Changement de résolution d'un projet peint (1K, 4K, 8K) |
| `patine_cli bench open [--strokes N]` | Ouverture d'un projet 4K, avec et sans caches de peinture |

Chaque bench affiche ses résultats et le budget visé. Comparez avec les mesures de référence dans les notes de conception du dépôt (`docs/design/`).

### Version

```bash
patine_cli --version
```
