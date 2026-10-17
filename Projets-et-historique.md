## Tout s'annule

Chaque modification du projet passe par une **commande annulable** : calques, masques, valeurs, traits de peinture, résolution, renommage, environnement…

- **Annuler** : Ctrl+Z (**Édition › Annuler**).
- **Rétablir** : Ctrl+Y (**Édition › Rétablir**).

Un geste continu (faire glisser un curseur, tourner l'environnement) ne crée **qu'une seule** entrée d'historique.

## Panneau Historique

L'Historique liste les opérations sous la ligne « Ouverture du projet », de la plus ancienne à la plus récente :
- l'état courant est en surbrillance ;
- les opérations annulées sont grisées ;
- **un clic sur une ligne revient à cet état**.

Faire une nouvelle modification après avoir annulé efface les lignes grisées.

| | |
| --- | --- |
| ![La vue](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m3_history-view.jpg) | ![L'Historique](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m3_history-panel.jpg) |

Annuler un trait de peinture est instantané : Patine a gardé une copie des petites zones (tuiles de 128 × 128 texels) que le trait a touchées, et les remet en place sans rien recalculer.

L'historique a un budget mémoire : les entrées les plus anciennes sont oubliées quand il est atteint.

## Projets `.patine`

| Action | Raccourci |
| --- | --- |
| **Fichier › Nouveau projet…** | Ctrl+N |
| **Fichier › Ouvrir…** | Ctrl+O |
| **Fichier › Enregistrer** | Ctrl+S |
| **Fichier › Enregistrer sous…** | Ctrl+Maj+S |

Un fichier `.patine` contient tout le projet :
- le mesh importé ;
- les texture sets, les calques et les masques ;
- les traits de peinture ;
- les images chargées (HDRI…) ;
- une vignette.

Ce sont les **traits** qui sont enregistrés, pas des pixels : la peinture est recalculée à l'ouverture, à n'importe quelle résolution. Des **caches de peinture** évitent ce recalcul : voir [[Résolution et export]].

L'enregistrement se fait en arrière-plan : on peut continuer à travailler pendant que la barre d'état affiche « Enregistrement… ». Le titre de la fenêtre porte le nom du projet, suivi de `*` tant qu'il y a des modifications non enregistrées.

On peut aussi ouvrir un projet au lancement (`patine_app projet.patine`), ou par double-clic si l'installateur a associé les fichiers `.patine` à Patine.

![Un projet rouvert](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m3_opened-full.jpg)

Les projets des versions précédentes s'ouvrent toujours : leur format est mis à jour à l'ouverture.

## Modifications non enregistrées

Nouveau projet, Ouvrir, Quitter et la fermeture de la fenêtre demandent quoi faire des modifications non enregistrées :
- **Enregistrer**, puis continuer ;
- **Ne pas enregistrer** ;
- **Annuler**.

## Enregistrement automatique et récupération

Toutes les **5 minutes**, si le projet a des modifications non enregistrées, Patine en écrit une copie à part :
- Windows : `%APPDATA%\Patine\autosave` ;
- Linux : `~/.local/share/patine/autosave`.

Une fermeture normale supprime cette copie.

Après un plantage, le lancement suivant propose de **récupérer** le projet (il revient marqué modifié, avec son chemin d'origine) ou de **supprimer la copie**. Deux instances de Patine ouvertes en même temps ne se gênent pas.

![Le dialogue de récupération](https://raw.githubusercontent.com/wiki/Farontir/platine/images/m3_recovery-dialog.jpg)

L'intervalle se change au lancement : `patine_app --autosave-interval 60` (en secondes).

## Renommer un texture set

**Double-clic** sur son nom dans le panneau **Texture sets**, puis **Entrée** pour valider ou **Échap** pour annuler. Pendant la saisie, Ctrl+Z annule la frappe, pas le projet.
