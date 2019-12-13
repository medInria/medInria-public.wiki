# Installation de l’environnement de développement

La liste des logiciels utiles au développement de medInria sont répertoriés ci-dessous.


## Liste des logiciels prérequis

|       |   |   |   |
|-------|---|---|---|
| **7Zip**<br/>Pour décompresser Boost.                                                          |[Téléchargement](https://www.7-zip.org/a/7z1900-x64.exe)                                                             | [Page officielle](https://www.7-zip.fr/)                     |  [Étapes d’installation](fr_win_7zip)         |
| **Boost**<br/>Bibliothèque C++ utile pour certaines fonctions mathématiques.                   |[Téléchargement](https://dl.bintray.com/boostorg/release/1.70.0/source/boost_1_70_0.7z)                              | [Page officielle](https://www.boost.org/)                    |  [Étapes d’installation](fr_win_Boost)        |
| **Qt5**<br/>Framework C++ sur lequel est forgé medInria.                                      |[Téléchargement](https://www.qt.io/download-thank-you)                                                               | [Page officielle](https://www.qt.io/)                        |  [Étapes d’installation](fr_win_Qt)           |
| **CMake**<br/>Pour la génération de la suite de compilation (solution Visual Studio ou autre). |[Téléchargement](https://github.com/Kitware/CMake/releases/download/v3.14.3/cmake-3.14.3-win64-x64.msi)              | [Page officielle](https://cmake.org/)                        |  [Étapes d’installation](fr_win_CMake)        |
| **Visual Studio 2017**<br/>Le compilateur pour medInria sous MS-Windows.                       |[Téléchargement](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)             | [Page officielle](https://visualstudio.microsoft.com/fr/vs/) |  [Étapes d’installation](fr_win_visualstudio) |
| _Accès aux codes_|--------------|---------------|---|                                                                                                                                                                                                                                            
| **Putty**<br/>Permet de générer des clés SSH pour Git.                                         |[Téléchargement](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.71-installer.msi)                     | [Page officielle](https://www.putty.org/)                    |  [Étapes d’installation](fr_win_putty)        |
| **Git**<br/>Git for Windows, le client Git pour Windows.                                       |[Téléchargement](https://github.com/git-for-windows/git/releases/download/v2.21.0.windows.1/Git-2.21.0-64-bit.exe)   | [Page officielle](https://gitforwindows.org/)                |  [Étapes d’installation](fr_win_git)          |
| **Tortoise Git**<br/>Permet l’intégration de Git à l’explorateur Windows.                      |[Téléchargement](https://download.tortoisegit.org/tgit/2.8.0.0/TortoiseGit-2.8.0.0-64bit.msi)                        | [Page officielle](https://tortoisegit.org/)                  |  [Étapes d’installation](fr_win_tortoise)     |
|       |   |   |   |


***
## Liste des logiciels fortement recommandés

|       |   |   |
|-------|---|---|
| **Process Explorer**<br/>Utile pour surveiller le processus de compilation et les instances de medInria en debug.  |[Téléchargement](https://download.sysinternals.com/files/ProcessExplorer.zip)                    | [Page officielle](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer) |
| **Notpad++**<br/>        Utile pour éditer simplement des sources ainsi que les fichiers CMake de medInria.        |[Téléchargement](https://notepad-plus-plus.org/repository/7.x/7.6.6/npp.7.6.6.Installer.x64.exe) | [Page officielle](https://notepad-plus-plus.org/fr/)                                        |
| **LLVM**<br/>            Utile pour vérifier le code via un plugin Visual Studio.                                   |[Téléchargement](https://llvm.org/)                                                              | [Page officielle](http://releases.llvm.org/8.0.0/LLVM-8.0.0-win64.exe)                      |



***
## Liste des logiciels potentiellement utiles

|       |   |   |
|-------|---|---|
| **Shell Link Extension**<br/>Utile pour visualiser ou créer des liens symboliques ou physique (symlink ou hardlink).  Ceci permet une gestion légère des dépendances de medInria aux dll des parties tierces (itk, vtk, Qt, …) et des plugins. |[Téléchargement](http://schinagl.priv.at/nt/hardlinkshellext/HardLinkShellExt_X64.exe)                           | [Page officielle](http://schinagl.priv.at/nt/hardlinkshellext/linkshellextension_fr.html) |
| **Dependency walker**<br/>   Utile pour explorer les dépendances (dll) d’un plugin et ainsi pouvoir déposer les bonnes dll dans le répertoire de medInria.                                                                                   |[Téléchargement](http://www.dependencywalker.com/depends22_x64.zip)                                              | [Page officielle](http://www.dependencywalker.com/)                                       |
| **Winmerge**<br/>            Utile pour effectuer des comparaisons et merges entre différentes versions d’un fichier ou d’un répertoire.                                                                                                        |[Téléchargement](https://netcologne.dl.sourceforge.net/project/winmerge/stable/2.16.2/WinMerge-2.16.2-Setup.exe) | [Page officielle](http://winmerge.org/)                                                   |



