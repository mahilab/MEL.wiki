## Chocolatey

To get started, download and install [Chocolatey](https://chocolatey.org/), a package manager for Windows similar to Linux's `apt-get`. Throughout this guide we will use Chocolatey to install most of our needed software, *but a direct link will always be provided to download and install software manually if you prefer*.

>**Note:** Always run Chocolatey from an **Administrator** Command Prompt or PowerShell terminal. You can do this by right clicking the Desktop, Start Menu, or Taskbar icon for the terminal and choosing `Run as Administrator`. Also, when installing command line tools, it may be necessary to restart you terminal before the tool will become visible.

## Git

The first program we need is [Git](https://git-scm.com/downloads), which provides command line source control and an interface to GitHub so you can download and keep up-to-date with MEL. Download it using Chocolatey (`choco`):

```shell
> choco install git    # install git using Chocolatey
> git --version        # make sure Git was installed correctly
```

Let's use Git to download all of MEL's source code. Open a terminal in the location you wish to keep MEL (the recommended location is `C:/Git/`) and run the following command:

```shell
> git clone https://github.com/mahilab/MEL    # make local copy of the MEL master repository
```

Git will download a local copy of all of MEL's source code to your computer. Changes you make to this copy are your own, and will not affect the master repository unless they are submitted for a pull request and accepted.

## CMake

MEL uses a very popular tool called [CMake](https://cmake.org/) to handle the automatic generation of C/C++ build files from MEL's source code. These "build files" could be a number of things depending on the target hardware and/or compiler being used with MEL. For example, when using Quanser hardware, MEL must be compiled with Microsoft Visual C++ (MSVC), so we use CMake to generate a Visual Studio solution `.sln` file from MEL's source files. Likewise, when using National Instruments Linux Real-Time hardware, MEL must be compiled using NI's GNU-based cross-compiler which is incompatible with MSVC or Visual Studio, so we generate a `.ninja` file to use with the cross-platform build tool Ninja. Go ahead and install CMake using `choco`:

```shell
> choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'    # install CMake, adding it to the system PATH
> cmake --version                                                 # make sure CMake was installed correctly
```

### Next: [[Native Windows DAQ Users (Quanser and NI DAQmx)|Building MEL for Windows]]
### Next: [[NI Linux Real-Time Device Users (myRIO and cRIO)|Installing NI Software]]







<!---

Detailed guides for using CMake to generate build files for you hardware will be presented later in this tutorial. For now, there are a few generic options you may wish to keep in mind:

|CMake Option|Effect|
|---|---|
|`MEL_STATIC`|Builds MEL as a static library (see bottom for details)|
|`DISABLE_LOG`|Disables MEL's built in error logging system|
|`EXAMPLES`|Builds MEL example applications|
|`MOVE_BINS`|Moves compiled binaries to top level of MEL in conventional `bin` and `lib` directories|
|`BUILD_DOC`|Builds MEL's HTML documentation ([Doxygen](http://www.stack.nl/~dimitri/doxygen/) must be installed)|

## Dynamic vs Static Compilation

By default, MEL is built as a dynamic library. On Windows, this is a `.dll` file, and on Linux it is a `.so` file. There are many reasons for this. First and foremost, MEL necessarily requires linkage to several external API libraries from different hardware vendors. By building MEL as a dynamic library, these libraries are bundled directly into MEL, meaning all you have to do is link you application against MEL. If you were to instead build MEL statically, you would also have to link your program against these external libraries, of which there may be several to keep track of. A second reason is that you will most likely use MEL for several different projects. Dynamic linkage allows you to share `MEL.dll` between all your projects and keep compile times and sizes at a minimum. Third, should the implementation of MEL functions change, you do not need to recompile your project; you simple need to swap the `MEL.dll` for the most recent version.

Of course, there are reasons you may want to compile MEL statically. For instance, if you want to keep your application to a single executable and require no dependency on `MEL.dll` you would link statically. Also, because there is some runtime overhead to linking dynamically, you may choose to compile statically if you are concerned with code execution and/or loading times (though the difference is likely imperceptible).

>**Note:** If you choose to compile and link MEL statically, you will need to read through MEL's `CMakeLists.txt` to figure out which libraries MEL is linking against, and link against these in your own application. In addition, your project MUST define the preprocessor variable `MEL_STATIC` (e.g. by adding `add_definitions(-DMEL_STATIC)` to your own `CMakeLists.txt`).

-->

