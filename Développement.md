## Compiler

Il faut [Rust](https://rustup.rs). La version exacte est fixée par `rust-toolchain.toml` et installée automatiquement par rustup. Sous Linux, il faut aussi les bibliothèques de fenêtrage :

```bash
sudo apt install libxkbcommon-dev libwayland-dev libx11-dev libxcursor-dev libxrandr-dev libxi-dev
```

Puis :

```bash
git clone git@github.com:Farontir/platine.git
```

```bash
cargo run --release -p patine_app
```

## Tester

```bash
cargo test --workspace
```

- Les tests GPU utilisent l'**adaptateur logiciel** (WARP sous Windows, lavapipe sous Linux) : ils tournent sans carte graphique, comme en intégration continue. `PATINE_TEST_ADAPTER=hardware` les lance sur la vraie carte.
- Chaque algorithme GPU (composition, procéduraux, peinture) a une **implémentation de référence sur le processeur**, et les tests vérifient que le GPU la suit.
- Les images de référence se régénèrent avec `PATINE_UPDATE_GOLDEN=1`.

Avant chaque commit :

```bash
cargo fmt --all && cargo clippy --workspace --all-targets -- -D warnings
```

```bash
cargo deny check
```

## Organisation du code

| Crate | Rôle |
| --- | --- |
| `patine_core` | Le document : projet, texture sets, calques, masques, traits ; commandes annulables ; format `.patine`. Sans dépendance au GPU ni à l'interface |
| `patine_mesh` | Import glTF, FBX, OBJ ; nettoyage, normales, tangentes ; topologie ; BVH |
| `patine_gpu` | Contexte wgpu, pool de textures avec budget mémoire, shaders WGSL (dossier `shaders/`, embarqués à la compilation) |
| `patine_render` | Viewport PBR, environnements, ombres, vue 2D |
| `patine_compositor` | Composition des calques et des masques, caches de peinture, évaluation à toute résolution |
| `patine_procedural` | Matériaux, bruits et motifs procéduraux |
| `patine_paint` | Rastérisation des traits, dynamique, symétrie, presets |
| `patine_app` | Application egui : panneaux, outils, raccourcis, traductions (dossier `i18n/`) |
| `patine_cli` | Ligne de commande et mesures |

Quelques principes d'architecture :
- **Le document est une donnée pure**, et le GPU n'en est qu'un cache recalculable. C'est ce qui rend possibles l'annulation, l'enregistrement et l'indépendance de résolution.
- **Toute modification passe par une commande** avec `apply` et `revert` ; l'interface n'écrit jamais dans le document.
- **Une seule fonction rastérise les traits**, pour la peinture en direct comme pour le rejeu : le rejeu est identique, à l'octet près.

## Documentation du projet

- [`docs/PLAN.md`](https://github.com/Farontir/platine/blob/main/docs/PLAN.md) : la source de vérité, avec la pile technique, l'architecture, les 18 jalons et les budgets de performance.
- [`docs/design/`](https://github.com/Farontir/platine/tree/main/docs/design) : une note de conception par jalon, avec ses choix, ses mesures, ses écarts au plan et sa checklist de tests manuels.
- **Tutoriel PDF des tests manuels** : il est généré à partir de captures de l'application. Les commandes sont dans `CLAUDE.md` (section Commandes).

## Publier une version

1. Incrémenter `version` dans `Cargo.toml` (`cargo build` met à jour `Cargo.lock`).
2. Écrire `docs/release-notes/vX.Y.Z.md`.
3. Pousser le tag :

```bash
git tag -a vX.Y.Z -m "Patine X.Y.Z" && git push origin vX.Y.Z
```

Le workflow `.github/workflows/release.yml` construit alors :
- l'installateur Windows (Inno Setup, `installer/patine.iss`) ;
- l'archive portable Windows ;
- l'archive Linux.

Il publie ensuite la release sur GitHub, avec `THIRD-PARTY-LICENSES.txt`.

## Contribuer

Les contributions sont les bienvenues : rapports de bugs, retours sur la tablette graphique, mesures sur d'autres cartes graphiques, code.
- Une modification de code va avec ses tests, et passe fmt, clippy et `cargo deny`.
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org).
- Pas de nouvelle dépendance sans justification ; licences permissives uniquement (MIT, Apache 2.0, BSD, zlib).
- Les assets ajoutés sont sous CC0 ou générés, avec leurs métadonnées de licence.
- Tout texte de l'interface passe par les fichiers de traduction `i18n/fr` et `i18n/en`.

Sauf mention contraire, une contribution est proposée sous la double licence du projet, MIT ou Apache 2.0.
