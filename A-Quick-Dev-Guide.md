# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Minimum supported OS

 * Ubuntu 16 / 18 / 20
 * Fedora 30
 * Mac 10.13
 * Windows 10

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Pre-requisites for running the binary

Qt5 is needed to launch the application:

 * for Ubuntu: qt5-default qttools5 qtdeclarative5 libqt5x11extras5 libqt5svg5 libqt5quick5
 * for Fedora: qt5


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Pre-requisites for compilation

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Linux

CMake should be >= CMake 3.3. You can check with `cmake --version`.

### On Deb based distributions (Debian, Ubuntu, Mint...)

```bash
sudo apt install git g++ cmake cmake-curses-gui cmake qt5-default libboost-all-dev
```
### On Ubuntu 20 with minimal installation

```bash
sudo apt install git cmake cmake-curses-gui qt5-default qttools5-dev qtdeclarative5-dev libqt5svg5-dev libqt5x11extras5-dev libboost-all-dev libxt-dev
```

### On Ubuntu 16
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && sudo apt-get update -y && sudo apt-get install gcc-7 g++-7 -y && sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7 && sudo update-alternatives --config gcc
```

### On RPM based distributions (Fedora, Red-Hat, OpenSUSE...)

```bash
yum install gcc gcc-g++ gcc-c++ git cmake qt5 qt-devel libXt-devel boost-devel qtwebkit-devel
```

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Mac

In a terminal: 
 * `xcode-select --install`
 * As on `https://brew.sh/`: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Then:

``` bash
brew update
brew install cmake
brew install qt5
brew install boost --with-python
```

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Windows

[See en_win_Development-environement-setup](https://github.com/Florent2305/medInria-public/wiki/en_win_Development-environement-setup)

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Compilation

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Linux & Mac

``` bash
git clone https://github.com/medInria/medInria-public.git
cd medInria-public && mkdir build
cd build
ccmake .. 
#CMAKE_BUILD_TYPE_externals_pro = RelWithDebInfo
#CMAKE_BUILD_TYPE_medInria = RelWithDebInfo
#medInria_BUILD_TYPE = RelWithDebInfo
#If you want the external projects source and build in a directory in medInria-public, not at the root:
#EP_CHECKBOX_ON_TOP_LEVEL = Off 
make -j8 [package]
```

In QtCreator:
 * Open the CMakeLists, and choose the compilation directory
 * Projects -> medInria -> Exec environment -> add env variables found in `build/superbuild/medInria.sh`: MEDINRIA_PLUGINS_DIR and MEDINRIA_PLUGINS_DIR_LEGACY
 * Cmake and compilation

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Windows

```
cmake .. -G "Visual Studio 16 2019" -A Win32 
# Or "Visual Studio 14 2015", "Visual Studio 15 2017", without the "-A Win32" parameter
msbuild ALL_BUILD.vcxproj /nologo /verbosity:minimal /maxcpucount /p:Configuration=Release
```
Or graphically: use CMake software, choose your source and build paths, configure, choose your Visual Studio version, fill parameters if needed, generate. Then open ALL_BUILD.vcxproj through CMake or your file manager, choose ALL_BUILD, and generate.

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Packaging

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Linux

```bash
make package
```
And wait a bit... a new binary file is created for your OS.

The generated file is a .zip, extract the file where you want.
In a terminal, run cd bin and `./medInria_launcher.sh`, or directly double-click on `medInria_launcher.sh`

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Mac

```bash
make package
```

And wait a bit... a new binary file is created for your OS.

The generated file is a .DMG, double-click on the binary and do the installation.
You can find the software in your list of application.

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Windows

You first need to compile everything in Release mode.
Open medInria-public in Visual Studio, right-click on the project called PACKAGE, "Project only", "Generate ...".
This can also be done in a Visual Studio Command Prompt with: 

```bash
cmake --build . --config Release --target package
```

The generated file is a .exe, double-click on the binary and do the installation.
You can find the software in your list of application.


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Run

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Linux and Mac

``` bash
./superbuild/medInria.sh [--debug]
```
 * Or with QtCreator.
 * Or, on Linux you can run the `medInria.sh` script in the package, in the `bin` directory. 
 * Or, on Mac, you can install the DMG package and run the application. 

## ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) On Windows

Through Visual Studio 2017, or installing the application.

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Add external projects

/!\ Future: a common way to add/compile external plugins into medInria