### Setting Up your Project Directory and CMakeLists.txt

Now you have the MEL library built and installed, it's time to create your own project which uses it. Here's a typical C++ folder structure and `CMakeLists.txt` you can start with:

>**Note:** You can save yourself some time by downloading the provided **[project template](https://github.com/mahilab/MEL/tree/master/template).**

```shell
MyProject             # top level of your project
├── CMakeLists.txt    # your top-level CMakeLists.txt
├── build             # conventionally where building occurs
├── include           # where your header files live
    ├── MyClass.hpp   # a class header file
    ├── ...           # more header files
├── src               # where your source files live
    ├── MyClass.cpp   # a class source file
    ├── ...           # more source files
    ├── my_app.cpp    # an application file defining main()
```

`CMakeLists.txt` would then look like this:
```cmake
# set minimum needed CMake version (always required)
cmake_minimum_required(VERSION 3.13)
# create your C++ project
project(MyProject VERSION 0.1.0 LANGUAGES CXX)
# find MEL::MEL and all available MEL::xxx modules
find_package(MEL REQUIRED)
# add your include directories
include_directories("include")
# create an app from your source files
add_executable(my_app "include/MyClass.hpp" "src/MyClass.cpp" "src/my_app.cpp")
# link your app to MEL libraries
target_link_libraries(my_app MEL::MEL)
```



If your're using MEL classes which target particular hardware, you need to link the the sub-module library that includes them. For example, to use Quanser devices:
```cmake
target_link_libraries(my_app MEL::quanser)
```
or to use myRIO:
```cmake
target_link_libraries(my_app MEL::myrio)
```
Note that we don't need to link to the core library MEL::MEL because MEL::quanser and MEL::myrio automatically import it as a dependency. You can also link against two compatible MEL sub-module libraries at once:
```cmake
target_link_libraries(my_app MEL::quanser MEL::myo)
```

### Building your Project

To generate your project build files, open a command prompt at the top level of your project directory and run:
```shell
> mkdir build                      # make build directory if it doesn't exist
> cd build                         # change directory to ./build
> cmake .. -G "GENERATOR STRING"   # call cmake with same generator used for MEL
```

> **Note:** If you are compiling for NI embedded systems (myRIO/cRIO), don't forget to set `CMAKE_TOOLCHAIN_FILE` when calling CMake on your project. 

> (e.g.`cmake .. -G Ninja -DCMAKE_TOOLCHAIN_FILE="../cmake/nilrt-arm-toolchain.cmake"`)

Now you can proceed to compile your project:

```shell
> cmake --build . --config Release
```

Those using native Windows hardware should be able to immediately run their executables. NI LRT device users will have to transfer the resulting binaries to the device over SFTP and execute them via SSH.

### Next: [[Setting Up a VS Code IDE|Setting Up a VS Code IDE]]

<!---

## Manual Visual Studio Setup (Windows Only)

<details>
  <summary>Click to Expand</summary>

> **Wait!:** Why aren't you just using the CMake template above?! CMake will automatically generate Visual Studio .sln solution files for you, sparing you of the tedious steps that follow. Once CMake generates the .sln file, you can use the Visual Studio IDE as you normally would.

First create a new Visual Studio solution and project. Go to ``File > New > Project``. Choose **Win32 Console Application**  and give your Project and Solution a name. In the following wizard, uncheck **Precompiled Headers** (unless you know what they are and want to use them).

Right-click your project in the Solution Explorer and select **Properties**. Set **Configuration** and **Platform** to the same configuration MEL was built with (either Release/Debug and x86/x64). 

Now make the following changes/additions:

- C/C++ > General > Additional Include Directories
    - **append:** `C:\path\to\...\MEL\include;`
- Linker > General > Additional Library Directories
    - **append:** `C:\path\to\...\MEL\build\{config};`
- Linker > Input > Additional Dependencies
    - **append:** `MEL.lib;`

where {config} is either Release or Debug. Note that if you built both configurations of MEL, you can set up both in Visual Studio be repeating the steps above but with the other **Configuration** selected. 

You should now be ready start your project. Make sure you are in the correct Configuration/Platform before you build your project. Finally, ensure that **`MEL.dll` will be visible by your executable by copying it to the location Visual Studio outputs your `.exe` upon build completion**.

> **Note:** If you built MEL statically, your project MUST define the preprocessor variable `MEL_STATIC` (append MEL_STATIC; to Configuration Properties > C/C++ > Preprocessor > Preprocessor Definitions). You will have to manually link your project against all of the external libraries MEL links against. To figure out which libraries are required, consult MEL's `CMakeLists.txt`.

</detail>

-->