# Tortoise Git

## Description
Tortoise Git apporte une gestion graphique pour Git et une excellente intégration à l'explorateur Windows.<br/>
Il est le strict équivalent pour Git de Tortoise SVN pour SVN.
 
## Utilisation
Dans le cadre de medInria **`Tortoise Git`** apporte beaucoup de souplesse graphique ainsi que TortoiseGitPlink.<br/>

## Pages relatives
 * [Téléchargement](https://download.tortoisegit.org/tgit/2.8.0.0/TortoiseGit-2.8.0.0-64bit.msi)
 * [Page officielle](https://tortoisegit.org/)

## Installation
### Procédure

Exécutez l'installeur.<br/><br/>
Sélectionnez `TortoiseGitPlink`.<br/>
[[/img/devenv/windows/tortoise/tortoise_1.PNG|alt="TortoiseGitPlink"]]<br/><br/>
Choisissez la langue de Tortoise. L'anglais est recommandé pour garder la cohérence avec le vocabulaire usuel de GIT.<br/>
[[/img/devenv/windows/tortoise/tortoise_2.PNG|alt="Langue"]]<br/><br/>
Indiquez l'emplacement de l’exécutable de Git si cela n'est pas automatiquement rempli. Par défaut le chemin devrait être `C:\Program Files\Git\bin`.<br/>
[[/img/devenv/windows/tortoise/tortoise_3.PNG|alt="Chemin de Git bin"]]<br/><br/>
Renseignez votre nom ou pseudo et votre email de développeur.<br/>
[[/img/devenv/windows/tortoise/tortoise_4.PNG|alt="Identité"]]<br/><br/>
Veillez à ce que SSH soit réglé sur `TortoiseGitPlink` et "Credential helper" sur `manager`.<br/>
Il peut être une bonne idée de continuer à personnaliser l'installation avec `Advanced...`.<br/>
[[/img/devenv/windows/tortoise/tortoise_5.PNG|alt="Athentication and credential store"]]<br/><br/>

### Post installation
Ouvrez les "Propriétés système" de Windows.<br/>
[[/img/devenv/windows/sshVar_1.PNG]]<br/><br/>
Cliquez sur `Variables d'environnement...`.<br/>
[[/img/devenv/windows/sshVar_2.PNG|alt="Propriétés système"]]<br/><br/>
Cliquez sur le bouton `Nouvelle...` du bas pour créer une nouvelle variable système.<br/>
[[/img/devenv/windows/sshVar_3.PNG|alt="Variables d'environnement"]]<br/><br/>
Nommez la variable `GIT_SSH` et donnez lui pour valeur le chemin complet vers `TortoiseGitPlink.exe`.<br/>
[[/img/devenv/windows/sshVar_4.PNG|alt="Nouvelle variable système"]]<br/><br/>

### Attention
 * De mauvaises options peuvent rendre le téléchargement de source intégrées aux CMakes et donc in fine à Visual Studio inopérant.<br/>
 * La création de la variable `GIT_SSH` est primordiale pour que Git puisse utiliser l'authentification par clé ssh en console ou intégrée à des chaines de compilation.

## Étape suivante
Cloner le dépôt git de medInria.
 
