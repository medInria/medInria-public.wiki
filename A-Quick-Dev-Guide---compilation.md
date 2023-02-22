# Compilation

## On Linux & Mac

``` bash
git clone https://github.com/medInria/medInria-public.git
cd medInria-public && mkdir build
cd build
ccmake .. 
#If you want the external projects source and build in a directory in medInria-public, not at the root:
#EP_CHECKBOX_ON_TOP_LEVEL = Off 
make -j8 [package]
```

In QtCreator:
 * Open `medInria-public/src/CMakeLists`, and choose the compilation directory: `medInria-public/build/medInria-build`
 * Projects -> medInria -> Exec environment -> add env variables found in `build/superbuild/medInria.sh`: MEDINRIA_PLUGINS_DIR and MEDINRIA_PLUGINS_DIR_LEGACY
 * Cmake and compilation

## On Windows

```
cmake .. -G "Visual Studio 16 2019" -A Win32 # or Win64 or x64 according to the version
# Or "Visual Studio 14 2015", "Visual Studio 15 2017", without the "-A Win32" parameter
msbuild ALL_BUILD.vcxproj /nologo /verbosity:minimal /maxcpucount /p:Configuration=Release
```
Or graphically: use CMake software, choose your source and build paths, configure, choose your Visual Studio version, fill parameters if needed, generate. Then open ALL_BUILD.vcxproj through CMake or your file manager, choose ALL_BUILD, and generate.

# Packaging

## On Linux

```bash
make package
```
And wait a bit... a new binary file is created for your OS.

The generated file is a .zip, extract the file where you want.
In a terminal, run cd bin and `./medInria_launcher.sh`, or directly double-click on `medInria_launcher.sh`

## On Mac

```bash
make package
```

And wait a bit... a new binary file is created for your OS.

The generated file is a .DMG, double-click on the binary and do the installation.
You can find the software in your list of application.

## On Windows

You first need to compile everything in Release mode.
Open medInria-public in Visual Studio, right-click on the project called PACKAGE, "Project only", "Generate ...".
This can also be done in a Visual Studio Command Prompt with: 

```bash
cmake --build . --config Release --target package
```

The generated file is a .exe, double-click on the binary and do the installation.
You can find the software in your list of application.


# Run

## On Linux and Mac

``` bash
./superbuild/medInria.sh [--debug]
```
 * Or with QtCreator.
 * Or, on Linux you can run the `medInria.sh` script in the package, in the `bin` directory. 
 * Or, on Mac, you can install the DMG package and run the application. 

## On Windows

Through Visual Studio 2017, or installing the application.

# Add external projects

/!\ Future: a common way to add/compile external plugins into medInria