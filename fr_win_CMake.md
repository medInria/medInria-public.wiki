# CMake

## Description
CMake est un outil logiciel multi-plateformes permettant de gérer le processus de construction d'un logiciel à l'aide d'une méthode indépendante du compilateur.
 
## Utilisation
Il sert à:
 * Télécharger les dépendances de medInria (ITK, VTK, etc)
 * Configurer la compilation
 * Génèrer les solutions et projets Visual Studio de medInria, des plugins, et des dépendances.

## Pages relatives
 * [Téléchargement](https://github.com/Kitware/CMake/releases/download/v3.14.3/cmake-3.14.3-win64-x64.msi)
 * [Page officielle](https://cmake.org/)

## Installation
### Procédure
Suivez l'installation par défaut de CMake

### Attention<br/>
Il est déconseillé d'ajouter CMake au path système car il vient avec certaines dll de Qt qui pourrait entrer en conflit avec la version installée de Qt.
Les dysfonctionnements provoqués par ce genre de problèmes sont difficile à identifier clairement, le débogage de cette situation peut être complexe.

## Installation suivante
L'instalation suivante est celle de Visual Studio.<br/>
**[Visual Studio](fr_win_visualstudio)**