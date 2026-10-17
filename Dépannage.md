## Installation et démarrage

**Windows affiche « Windows a protégé votre ordinateur »**

Les exécutables de Patine ne sont pas encore signés. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Le message ne revient plus pour cette version.

**Patine ne démarre pas, ou affiche « Patine n'a pas pu démarrer »**

Le message qui suit donne la cause. La plus fréquente : aucune carte graphique compatible. Patine demande Vulkan ou DirectX 12.
- Mettez à jour le pilote graphique depuis le site du fabricant (NVIDIA, AMD, Intel).
- Sur un portable à deux cartes graphiques, Patine choisit la plus puissante ; vérifiez que son pilote est installé.
- Sous Linux, installez le pilote Vulkan (`mesa-vulkan-drivers` pour AMD et Intel).

**La barre d'état n'indique pas la carte graphique attendue**

Patine choisit la carte la plus performante. La console (onglet **Console**) donne le nom de la carte retenue, son API et ses capacités.

## Import

**« Un objet n'a pas de coordonnées UV »**

Le message nomme l'objet. Dépliez ses UV dans votre logiciel de modélisation (dans Blender : *UV › Smart UV Project*, par exemple), puis réexportez.

**Mon modèle n'a qu'un texture set, je voudrais en avoir plusieurs**

Un texture set correspond à un matériau du mesh. Assignez des matériaux différents aux parties concernées dans votre logiciel de modélisation, puis réimportez.

**Des UV hors du carré 0–1 (UDIM)**

Les tuiles UDIM ne sont pas encore prises en charge ; la console signale les sommets concernés.

## Peinture

**Le curseur est gris et rien ne se peint**

Sélectionnez un **calque de peinture**, ou un **effet de peinture** dans un masque. Le clic gauche ne peint que sur eux ; un message le rappelle sinon.

**« La brosse ne peint aucun canal de ce calque »**

Aucun des canaux cochés dans la brosse n'existe sur ce calque. Cochez au moins un canal dans la section **Canaux peints**.

**Je peins mais rien ne change à l'écran**

Plusieurs causes possibles :
- un calque du dessus couvre peut-être le vôtre : masquez-le avec son œil pour vérifier ;
- le mode d'affichage montre peut-être un autre canal (F1) ;
- l'opacité du calque ou de la brosse est peut-être à 0.

**La tablette ne donne pas de pression**

- La console doit afficher « tablet service connected » au lancement. Sinon, vérifiez que le pilote de la tablette est installé et que Windows Ink est activé dans ses réglages.
- Vérifiez la courbe de pression **Taille** de la brosse : si elle est **Désactivée**, la pression ne change pas la taille.

**La symétrie peint au mauvais endroit**

La symétrie se fait autour de l'origine de l'objet. Centrez le modèle sur l'origine dans votre logiciel de modélisation, puis réimportez.

## Mémoire et performances

**Patine s'est fermé en passant un texture set en 8K**

En 8K, chaque calque peint occupe 768 Mo de mémoire graphique, en plus des canaux. Restez en 4K, ou réduisez le nombre de calques peints. Patine ne prévient pas encore avant ce changement de résolution. Votre travail est sauvé par l'enregistrement automatique : voir [[Projets et historique]].

**L'ouverture d'un projet est lente**

Patine rejoue les traits de peinture à l'ouverture. Enregistrez avec **Fichier › Enregistrer les caches de peinture** coché : les ouvertures suivantes chargent la peinture directement. Voir [[Résolution et export]].

**Mesurer sa machine** : voir les commandes `bench` de [[Ligne de commande]].

## Où sont mes fichiers ?

| Quoi | Windows | Linux |
| --- | --- | --- |
| Enregistrements automatiques | `%APPDATA%\Patine\autosave` | `~/.local/share/patine/autosave` |
| Presets de brosse | `%APPDATA%\Patine\presets` | `~/.local/share/patine/presets` |
| Environnements livrés | `assets\environments`, à côté de `patine_app.exe` | `assets/environments`, à côté de `patine_app` |

Les variables d'environnement `PATINE_AUTOSAVE_DIR`, `PATINE_PRESETS_DIR` et `PATINE_ASSETS` changent ces emplacements.

## Signaler un problème

Ouvrez une [issue](https://github.com/Farontir/platine/issues) avec :
- la version (**Aide › À propos**) et votre système ;
- la carte graphique (barre d'état) ;
- les étapes pour reproduire le problème ;
- le contenu de la **Console** : mettez le niveau minimal sur *Débogage* avant de reproduire.

Si possible, joignez le projet `.patine`, ou un mesh qui pose problème.
