![L'interface au démarrage](https://raw.githubusercontent.com/wiki/Farontir/platine/images/interface_fr-full.jpg)

## Les panneaux

La fenêtre est découpée en neuf panneaux :

| Emplacement | Panneau | Rôle |
| --- | --- | --- |
| Centre | **Vue 3D** | Le modèle éclairé, où l'on peint ([[Viewport]]) |
| Centre | **Vue 2D** | Le texture set courant dans l'espace UV ([[Texture sets et canaux]]) |
| En haut à droite | **Calques** | La pile de calques du texture set courant ([[Calques]]) |
| En haut à droite | **Texture sets** | Les matériaux du modèle, leurs canaux et leur résolution |
| En bas à droite | **Propriétés** | Les réglages de ce qui est sélectionné : calque, masque, effet ou brosse |
| En bas à droite | **Paramètres d'affichage** | Environnement, exposition, tone mapping, fond, ombres, mode d'affichage |
| En bas à droite | **Historique** | Toutes les opérations, annulables ([[Projets et historique]]) |
| En bas | **Bibliothèque** | Matériaux, bruits et motifs procéduraux ([[Matériaux procéduraux]]) |
| En bas | **Console** | Les messages de l'application |

**La barre d'état**, tout en bas, indique :
- la carte graphique et l'API utilisées (Vulkan, DirectX 12) ;
- le projet ouvert ;
- au survol du modèle, le triangle, le polygone et l'objet sous le curseur ;
- « Enregistrement… » pendant un enregistrement.

La mémoire graphique des textures s'affiche en bas du panneau **Texture sets**.

### Réorganiser

- **Déplacer un panneau** : faites glisser son onglet vers un bord ; un aperçu montre où il s'ancrera.
- **Détacher** : faites glisser l'onglet hors de la fenêtre ; il devient une fenêtre flottante, que l'on peut réancrer.
- **Revenir à la disposition d'origine** : **Affichage › Réinitialiser la disposition**.

## Langue

Patine est en **français** et en **anglais**. La langue du système est choisie au premier lancement ; le menu **Langue** bascule toute l'interface à chaud, sans redémarrer.

![L'interface en anglais](https://raw.githubusercontent.com/wiki/Farontir/platine/images/interface_en-full.jpg)

## Console

La console reçoit les messages de l'application :
- démarrage, carte graphique choisie et ses capacités ;
- durées d'import et d'ouverture ;
- avertissements.

La liste **Niveau minimal** filtre les messages (Erreurs, Avertissements, Informations, Débogage, Trace), et **Effacer** vide la liste.

![La console après un import](https://raw.githubusercontent.com/wiki/Farontir/platine/images/helmet_console-console.jpg)

C'est le premier endroit où regarder quand quelque chose ne va pas : voir [[Dépannage]].

## À propos

**Aide › À propos de Patine** affiche la version.

## Profileur (pour les curieux)

**Affichage › Profileur** (Ctrl+Maj+P) démarre le serveur de profilage [puffin](https://github.com/EmbarkStudios/puffin), dont la console indique le port. Le programme `puffin_viewer` s'y connecte et montre, image par image, le temps passé dans chaque étape : composition, peinture, rendu.

## Menus

| Menu | Contenu |
| --- | --- |
| **Fichier** | Nouveau projet, Ouvrir, Enregistrer, Enregistrer sous, Enregistrer les caches de peinture, Quitter |
| **Édition** | Annuler, Rétablir, Supprimer, Grouper dans un dossier |
| **Peinture** | Nouveau calque de peinture, Brosse, Gomme, Pipette, taille et dureté de la brosse, Symétrie miroir X |
| **Affichage** | Cadrer le mesh, Orthographique, Fil de fer, Ombres, canal isolé, masque, Profileur, Réinitialiser la disposition |
| **Langue** | English, Français |
| **Aide** | À propos de Patine |

Tous les raccourcis : [[Raccourcis]].
