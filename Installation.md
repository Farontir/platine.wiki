Patine se télécharge sur la page [Releases](https://github.com/Farontir/platine/releases) du dépôt.

## Configuration requise

- **Système** : Windows 10 ou 11 (64 bits), ou Linux 64 bits récent (glibc 2.35 ou plus, par exemple Ubuntu 22.04).
- **Carte graphique** : compatible **Vulkan** ou **DirectX 12**, avec un pilote à jour. Toute carte NVIDIA, AMD ou Intel des dix dernières années convient.
- **Mémoire graphique** : elle dépend de la résolution des textures. Une texture 4096² coûte 128 Mo par canal couleur et 32 Mo par canal en niveaux de gris. Un projet 4K de 30 calques tient en moins de 6 Go. Voir [[Résolution et export]].

## Windows : avec l'installateur

1. Télécharger `Patine-x.y.z-windows-x64-setup.exe`.
2. Le lancer. Les exécutables ne sont pas signés : si Windows SmartScreen affiche « Windows a protégé votre ordinateur », cliquer sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Choisir la langue de l'installateur (français ou anglais), puis :
   - **pour moi seulement** (par défaut) : installation dans votre profil, sans droits administrateur ;
   - **pour tous les utilisateurs** : installation dans `Program Files`, avec les droits administrateur.
4. Options :
   - **Créer une icône sur le Bureau** ;
   - **Ouvrir les projets .patine avec Patine**, pour ouvrir un projet par double-clic.
5. Patine est maintenant dans le menu Démarrer.

L'installateur copie :
- l'application (`patine_app.exe`) et l'outil en ligne de commande (`patine_cli.exe`) ;
- les deux environnements HDR livrés ;
- les licences, dont `THIRD-PARTY-LICENSES.txt`, les licences des bibliothèques incluses.

**Mettre à jour** : lancer l'installateur de la nouvelle version, qui remplace l'ancienne.

**Désinstaller** : *Paramètres › Applications › Patine › Désinstaller*. Vos projets, presets de brosse et réglages ne sont pas supprimés.

## Windows : sans installation (version portable)

1. Télécharger `Patine-x.y.z-windows-x64-portable.zip`.
2. Le décompresser où vous voulez (une clé USB convient).
3. Lancer `Patine\patine_app.exe`.

Gardez le dossier `assets` à côté de l'exécutable : il contient les environnements HDR livrés.

## Linux

```bash
tar xzf patine-0.1.3-linux-x64.tar.gz
```

```bash
./patine-0.1.3-linux-x64/patine_app
```

Il faut un pilote Vulkan : `mesa-vulkan-drivers` pour les cartes AMD et Intel, ou le pilote propriétaire NVIDIA. Patine fonctionne sous X11 et sous Wayland.

## Vérifier que tout fonctionne

Au lancement, une page de chargement prépare la carte graphique, les vues et les matériaux. Elle dure de une à quelques secondes.

![La page de chargement](https://raw.githubusercontent.com/wiki/Farontir/platine/images/chargement.jpg)

L'interface s'ouvre ensuite sur un studio gris, et la barre d'état (en bas) affiche la carte graphique utilisée, par exemple `GPU : NVIDIA GeForce RTX 3080 Ti (Vulkan)`. Si Patine ne démarre pas, voir [[Dépannage]].

Ensuite : [[Premiers pas]].
