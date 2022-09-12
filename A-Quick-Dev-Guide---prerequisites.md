# Minimum supported OS

 * Ubuntu 20
 * Fedora 33
 * Mac 10.13
 * Windows 10

# Pre-requisites for running the binary

 * for Ubuntu: `sudo apt-get install python-dev qt5-default libqt5quick5`
 * for Fedora: `sudo yum install qt5-qtsvg-devel mesa-libGLU-devel`


# Pre-requisites for compilation

## On Linux

CMake should be >= CMake 3.19. You can check with `cmake --version`.

Qt version has to be 5.12 or 5.13. You can check with `qmake --version`.

### On Ubuntu

```bash
sudo apt install git g++ cmake cmake-curses-gui qt5-default libboost-all-dev
```
On Ubuntu 20 with *minimal installation* or on Windows 10 *with WSL2*:
```bash
sudo apt install git g++ cmake cmake-curses-gui qt5-default libboost-all-dev qttools5-dev qtdeclarative5-dev libqt5svg5-dev libqt5x11extras5-dev libxt-dev libclang-common-8-dev
```

### On Fedora

```bash
sudo yum install cmake qt5-qtbase-devel libXt-devel boost-devel qtwebkit-devel qt5-qttools qt5-qttools-devel qt5-qtdeclarative-devel qt5-qtx11extras-devel qt5-qtsvg-devel
```

## On Mac

In a terminal: 
 * `xcode-select --install`
 * As on `https://brew.sh/`: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Then:

``` bash
brew update
brew install cmake
brew install qt5
brew install boost
```

## On Windows

[See en_win_Development-environement-setup](https://github.com/Florent2305/medInria-public/wiki/en_win_Development-environement-setup)

To compile the application on Windows with WSL2 through Ubuntu please look at the Linux part of this tutorial.

