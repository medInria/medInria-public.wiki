# PuTTY

## Description
PuTTY est un client SSH.
 
## Utilisation
Dans le cadre de medInria **`PuTTY`** apporte la génération des clés SSH. Les clés SSH sont indispensables pour les "parties privées" de medInria et facilitent grandement les "transactions avec github".

## Pages relatives
 * [Téléchargement](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.71-installer.msi)
 * [Page officielle](https://www.putty.org/)

## Installation
### Procédure
Suivez l’installation par défaut de PuTTY.

### Post installation
Dans une console dans le répertoire de l'utilisateur courant exécutez la commande `mkdir .ssh`<br/>
[[/img/devenv/windows/sshKey.PNG|alt="création du dossier de clé ssh"]]<br/><br/>
Exécutez `PuTTYgen`.<br/><br/>
[[/img/devenv/windows/putty/puttygen_1.PNG|alt="Exécution du générateur de clé SSH"]]<br/><br/>
Générez une paire de clé publique/privée en cliquant sur `Generate`, puis agitez la souris dans le cadre `Key`.<br/>
[[/img/devenv/windows/putty/puttygen_2.PNG|alt="Génération des clés SSH"]]<br/><br/>
Entrez une passphrase et copiez/collez la clé publique OpenSSH dans votre compte github si vous en disposez d'un.<br/>
[[/img/devenv/windows/putty/puttygen_3.PNG|alt="Passphrase de protection des clés SSH"]]<br/><br/>
Sauvegardez les clés dans le dossier .ssh<br/><br/>
[[/img/devenv/windows/putty/puttygen_4.PNG|alt="Exécution du générateur de clé SSH"]]<br/><br/>

### Attention<br/>
Il est important de rester cohérent dans les nom des clés.

## Installation suivante
L’installation suivante est celle de `Git for Windows`.<br/>
**[Git](fr_win_git)**
 
