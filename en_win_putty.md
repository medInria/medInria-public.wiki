# PuTTY

## Description
PuTTY is a SSH client.
 
## Usage
As part of medInria `PuTTY` generates the SSH keys. <br/>
**IMPORTANT**: SSH keys are essential for 'private parties' of medInria and greatly facilitate exchanges with Github.

## Pages relatives
 * [Download](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.71-installer.msi)
 * [Official website](https://www.putty.org/)

## Installation
### Process
Follow the default PuTTY installation.

### Post installation
In a console in the current user's directory, run the `mkdir .ssh` command <br/>
[[/img/devenv/windows/sshKey.PNG|alt="creating the .ssh key folder "]] <br/> <br/>
Run `PuTTYgen`. <br/> <br/>
[[/img/devenv/windows/putty/puttygen_1.PNG|alt="Execution of the SSH Key Generator "]] <br/> <br/>
Generate a public / private key pair by clicking `Generate`, then swipe in the` Key` box. <br/>
[[/img/devenv/windows/putty/puttygen_2.PNG|alt="SH Key Generation "]] <br/> <br/>
Enter a passphrase and copy / paste the OpenSSH public key into your github account if you have one. <br/>
[[/img/devenv/windows/putty/puttygen_3.PNG|alt="SH Key Protection Assignment "]] <br/> <br/>
Save the keys in the .ssh folder <br/> <br/>
[[/img/devenv/windows/putty/puttygen_4.PNG|alt="Scr key generator execution "]] <br/> <br/>

### Warning<br/>
It is important to stay consistent in the names of the keys.

## Next installation
Next installation is `Git for Windows`.<br/>
**[Git](en_win_git)**
 
