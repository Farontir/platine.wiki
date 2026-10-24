## Installation et démarrage

**Windows affiche « Windows a protégé votre ordinateur »**

Les exécutables de Patine ne sont pas encore signés. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Le message ne revient plus pour cette version.

**Patine ne démarre pas, ou affiche « Patine n'a pas pu démarrer »**

Le message qui suit donne la cause. La plus fréquente : aucune carte graphique compatible. Patine demande Vulkan ou DirectX 12.
- Mettez à jour le pilote graphique depuis le site du fabricant (NVIDIA, AMD, Intel).
- Sur un portable à deux cartes graphiques, Patine choisit la plus puissante ; vérifiez que son pilote est installé.
- Sous Linux, installez le pilote Vulkan (`mesa-vulkan-drivers` pour AMD et Intel).

**La fenêtre reste blanche au démarrage, ou la page de chargement n'avance plus**

Depuis la version 0.1.2, Patine s'ouvre sur une **page de chargement** : une barre de progression et l'étape en cours (vues, calques, matériaux, environnement, projet). Le chargement dure de une à quelques secondes. Sur un ordinateur lent ou avec le rendu logiciel, il peut prendre une minute ; la page reste animée pendant ce temps.

- **Versions 0.1.0 et 0.1.1** : la fenêtre restait blanche pendant ce chargement. En 0.1.0, sur un PC sans pilote Vulkan, DirectX 12 compilait en plus les shaders avec un compilateur très lent : une minute ou plus. **Installez la dernière version.**
- **Version 0.1.2** : Patine pouvait se fermer pendant la page de chargement, avec une erreur « Validation Error » (`Surface::configure`), surtout sur les ordinateurs lents. **Installez la 0.1.3 ou une version plus récente.**
- Si la fenêtre reste blanche, ou si la page n'avance plus pendant plusieurs minutes, essayez une autre API graphique. Dans une invite de commandes, allez dans le dossier d'installation (par défaut `%LOCALAPPDATA%\Programs\Patine`), puis lancez :
  - `patine_app --gpu vulkan`, ou `patine_app --gpu dx12` : force une API ;
  - `patine_app --gpu software` : rendu logiciel de Windows. Il est lent, mais ne dépend pas du pilote. S'il fonctionne, c'est le pilote graphique qui est en cause.

  Pour garder un réglage, copiez le raccourci de Patine, puis ajoutez l'option à la fin de sa *Cible*.
- Envoyez le journal (voir ci-dessous) dans une [issue](https://github.com/Farontir/platine/issues). Il indique l'étape du démarrage où Patine s'est arrêté.

**Le journal**

Chaque session écrit son journal dans `%APPDATA%\Patine\logs\patine.log` sous Windows, et dans `~/.local/share/patine/logs/patine.log` sous Linux. Le journal de la session précédente reste dans `patine.previous.log` : après un plantage, relancer Patine ne l'efface pas. Pour ouvrir le dossier sous Windows, tapez `%APPDATA%\Patine\logs` dans la barre d'adresse de l'Explorateur.

On y trouve, avec leur durée :
- la carte graphique et l'API choisies ;
- les étapes du démarrage (« startup: … »), jusqu'à « interface ready » ;
- les avertissements et les erreurs.

Le journal existe à partir de la version 0.1.1.

**La barre d'état n'indique pas la carte graphique attendue**

Patine choisit la carte la plus performante. La console (onglet **Console**) donne le nom de la carte retenue, son API et ses capacités. L'option `--gpu` (voir [[Ligne de commande]]) change d'API.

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
| Journal | `%APPDATA%\Patine\logs` | `~/.local/share/patine/logs` |
| Environnements livrés | `assets\environments`, à côté de `patine_app.exe` | `assets/environments`, à côté de `patine_app` |

Les variables d'environnement `PATINE_AUTOSAVE_DIR`, `PATINE_PRESETS_DIR`, `PATINE_LOG_DIR` et `PATINE_ASSETS` changent ces emplacements.

## Signaler un problème

Ouvrez une [issue](https://github.com/Farontir/platine/issues) avec :
- la version (**Aide › À propos**) et votre système ;
- la carte graphique (barre d'état) ;
- les étapes pour reproduire le problème ;
- le fichier `patine.log` (voir **Le journal** plus haut), ou le contenu de la **Console**.

Si possible, joignez le projet `.patine`, ou un mesh qui pose problème.
