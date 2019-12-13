# Git for Windows

## Description
Git for Windows est, comme son nom l'indique, le client Git.
 
## Utilisation
Dans le cadre de medInria **`Git for Windows`** permet de versionner le code source et d’effectuer les transactions avec GitHub.<br/>

## Pages relatives
 * [Téléchargement](https://github.com/git-for-windows/git/releases/download/v2.21.0.windows.1/Git-2.21.0-64-bit.exe)
 * [Page officielle](https://gitforwindows.org/)

## Installation
### Procédure
Exécutez l’installeur de `Git for Windows`.<br/><br/>
[[/img/devenv/windows/git/git_1.PNG|alt=""]]<br/><br/>
Sélectionnez votre éditeur préféré pour que GIT puisse l'utiliser, par exemple Notepad++ si vous l'avez déjà installé.<br/>
[[/img/devenv/windows/git/git_2.PNG|alt="Sélection de l'éditeur de texte"]]<br/><br/>
Sélectionnez `Git from the command line and also from 3rd-party software` et ne surtout pas utiliser `Use Git from Git Bash only`.<br/>
[[/img/devenv/windows/git/git_3.PNG|alt="Rendre Git accessible aux autres logiciels types CMake et Visual"]]<br/><br/>
Sélectionnez `Use the native Windows Secure Channel Library`.<br/>
[[/img/devenv/windows/git/git_4.PNG|alt="Windows Secure Channel Library"]]<br/><br/>
Sélectionnez `Checkout Windows-style, commit Unix-style line endings`.<br/>
[[/img/devenv/windows/git/git_5.PNG|alt="Styles des fin de lines"]]<br/><br/>
Il est fortement recommandé d'utiliser l'option `Use Windows default console windows`, qui a une bonne intégration avec CMake et Visual Studio.<br/>
[[/img/devenv/windows/git/git_6.PNG|alt="Option de console"]]<br/><br/>
Finalisation de l’installation.<br/>
[[/img/devenv/windows/git/git_7.PNG|alt="fin"]]<br/><br/>

### Attention<br/>
De **mauvaises options** peuvent rendre le téléchargement de source intégrées aux **CMakes** et donc in fine à **Visual Studio** inopérant.

## Installation suivante
L’installation suivante est celle de `Tortoise Git`.<br/>
**[Tortoise](fr_win_tortoise)**
 
