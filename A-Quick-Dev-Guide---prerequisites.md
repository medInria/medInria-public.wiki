# Minimum supported OS

 * Ubuntu 16 / 18 / 20
 * Fedora 30
 * Mac 10.13
 * Windows 10

# Pre-requisites for running the binary

Qt5 is needed to launch the application:

 * for Ubuntu: qt5-default qttools5 qtdeclarative5 libqt5x11extras5 libqt5svg5 libqt5quick5
 * for Fedora: qt5


# Pre-requisites for compilation

## On Linux

CMake should be >= CMake 3.3. You can check with `cmake --version`.

### On Deb based distributions (Debian, Ubuntu, Mint...)

```bash
sudo apt install git g++ cmake cmake-curses-gui qt5-default libboost-all-dev
```
### On Ubuntu 20 with *minimal installation* or on Windows 10 *with WSL2*

```bash
sudo apt install git g++ cmake cmake-curses-gui qt5-default libboost-all-dev qttools5-dev qtdeclarative5-dev libqt5svg5-dev libqt5x11extras5-dev libxt-dev libclang-common-8-dev
```

### On Ubuntu 16
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && sudo apt-get update -y && sudo apt-get install gcc-7 g++-7 -y && sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7 && sudo update-alternatives --config gcc
```

### On RPM based distributions (Fedora, Red-Hat, OpenSUSE...)

```bash
yum install gcc gcc-g++ gcc-c++ git cmake qt5 qt-devel libXt-devel boost-devel qtwebkit-devel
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

