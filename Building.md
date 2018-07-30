Because MEL is a cross-platform library supporting multiple third party hardware and devices each using different compilers, building it from source is a fairly non-trivial process. Fortunately with the use of a few common build tools, we have made this process as simple as possible for end users.

## Cloning MEL with Git

The first step to building MEL is, of course, downloading all of it's source material. Open a terminal in the location you wish to keep MEL and run the following `git` command:

```shell
> git clone https://github.com/epezent/MEL # make local copy of MEL repository
```

This will download a local copy of all of MEL's source code to your computer. Changes you make to this copy are your own, and will not affect the master repository unless they are submitted for a pull request and accepted (see [[Contributing|Contribution]]).

## Generating Build Files with CMake

MEL uses a very popular tool called [CMake](https://cmake.org/) to handle the automatic generation of C/C++ build files from MEL's source code. These "build files" could be a number of things, such as a Make `makefile`, a Ninja `build.ninja` file, or a Visual Studio `.sln` solution file. Which type of build files are generated depends on the target hardware and/or compiler being used with MEL. For example, when using Quanser hardware, MEL must be compiled with MSVC, so we use CMake to generate a Visual Studio solution from MEL's source files. Likewise, when using NI RT Linux hardware, MEL must be compiled using NI's GNU-based cross-compiler which cannot be built with Visual Studio, so we use tools like Ninja or Make. Note that the logic and options CMake uses to generate build files are all located in a single file in MEL's root called `CMakeLists.txt`. You shouldn't ever need to modify this file directly.

The first step to using CMake is to create an out-of-place build folder. Picking back up in the same terminal as before, run the following commands:

```shell
> cd MEL       # change directory to ./MEL
> mkdir build  # make new directory for our out-of-place build
> cd build     # change directory to ./MEL/build
```
> **Note:** Here we have named our build folder `build`. We could have named this folder anything, and if you plan to build MEL for multiple devices/platforms, it's suggested you use a unique name such as `build-quanser`, `build-myrio`, etc.

At this point, you must decide which which generator and options CMake should use. This is largely dependent on which hardware you are compiling MEL for. Use the following chart to help you decide

|Hardware|CMake Generator|CMake Option|
|---|---|---|
|**QuanserDAQs**|`Visual Studio 15 2017` (Windows 32-bit) <br> `Visual Studio 15 2017 Win64` (Windows 64-bit)|`QUANSER`|
|**NI myRIO**|`Ninja` (Windows/Linux host) <br> `MinGW Makefiles` (Windows host) <br> `Unix Makefiles` (Linux host)|`NI_ARM`|
|**NI cRIO**|`Ninja` (Windows/Linux host) <br> `MinGW Makefiles` (Windows host) <br> `Unix Makefiles` (Linux host)|`NI_X64`|
|**Myo**|`Visual Studio 15 2017` (Windows 32-bit) <br> `Visual Studio 15 2017 Win64` (Windows 64-bit)|`MYO`|

In addition to hardware specific options, there are a few generic options you may wish to enable:

|CMake Option|Effect|
|---|---|
|`EXAMPLES`|Builds MEL example applications|
|`TESTS`|Builds MEL unit tests|
|`MOVE_BINS`|Moves compiled binaries to top level of MEL in conventional `bin` and `lib` directories|
|`BUILD_DOC`|Builds MEL's HTML documentation ([Doxygen](http://www.stack.nl/~dimitri/doxygen/) must be installed)|

Once you've decided which generator and options are required, you can call CMake to generate the build files. Picking back up on our terminal session, here are a few examples of how this may look:

**Example 1: Quanser hardware for 64-bit Windows**
```shell
> cmake .. -G "Visual Studio 15 2017 Win64" -DQUANSER=ON
```

**Example 2: Quanser hardware for 64-bit Windows w/ Myo support and MEL examples**
```shell
> cmake .. -G "Visual Studio 15 2017 Win64" -DQUANSER=ON -DMYO=ON -DEXAMPLES=ON
```

**Example 3: NI myRIO w/ MEL examples**
```shell
> cmake .. -G "Ninja" -DNI_X64=ON -DEXAMPLES=ON
```

Breaking these commands down, `cmake ..` calls CMake and tells it to look one directory up for `CMakeLists.txt`, `-G "STRING"` sets the generator, and `-D[OPT]=ON` turns the specified option on. By default, all options are off, so you needn't ever say `-D[OPT]=OFF`.

Once CMake has completed, the build folder will be populated with all of the necessary build files (e.g `makefiles`, `ninja.build`, `.sln` files, etc) among other CMake specific files. Next, we move on to compiling MEL from the generated build files.

## Compiling Build Files

Finally, we reach the point where we actually compile MEL. This will be different depending on the generator you used:

**Visual Studio**

There a couple options here. The easiest is to let CMake's `build` command do all the hard work. In the same terminal as before:
```shell
> cmake --build . --config Release
```
This will compile MEL under the `Release` configuration. You could also use `Debug` here as well if you want that configuration instead. The other option is to just open the generated `MEL.sln` file, where you can use Visual Studio's GUI interface to build MEL.

The MEL library binary will be compiled to `MEL/build/Release/MEL.lib` and example binaries will be compiled to `MEL/build/examples/Release/`.

**Make / Ninja**

Compiling with `Make` and `Ninja` is super simple. In the same terminal as before just call:

```shell
> make
```
or
```shell
> ninja
```
The MEL library binary will be compiled to `MEL/build/MEL.lib` and example binaries will be compiled to `MEL/build/examples/`.

>**Note:** If you have the `MOVE_BINS` CMake option enabled, `MEL.lib` will be moved to `MEL/lib/` and example/test applications will be moved to `MEL/bin`. This is convenient if you only intend to build MEL for a single platform. If you are building for multiple platforms (e.g. cross compiling multiple NI architectures), this is not a good idea as the binaries will overwrite and or conflict with each other.
