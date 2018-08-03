## Creating Projects for MEL

After the build/compile process has completed, the library binary will be output to `MEL/lib/`. To use MEL, you simply need to include the `MEL/include` directory and link to MEL.

### With CMake

Since you already have CMake installed, here's a typical CMake folder structure and `CMakeLists.txt` to get you started:
```
my_project
├── bin
├── build
├── include
|   ├── MyClass.hpp
|   ├── ...
├── src
|   ├── MyClass.cpp
|   ├── ...
|   ├── main.cpp
├── CMakeLists.txt
```

The `CMakeLists.txt` would then look like this:

```cmake
cmake_minimum_required(VERSION 3.7)
# enable C++11
set(CMAKE_CXX_STANDARD 11)
# create project
project(MyProject)
# set binary output location (optional, but recommended)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/bin")
# include directories (your includes and MEL's)
include_directories("include" "/path/to/.../MEL/include")
# indicate where MEL.lib is
link_directories("/path/to/.../MEL/lib")
# create application
add_executable(MyApp include/MyClass.hpp src/MyClass.cpp ... src/main.cpp)
# link MEL
target_link_libraries(MyApp MEL)
```
Finally, to build your project open a command prompt at the top level of your project directory and run:
```shell
cd build                         # change directory to ./build
cmake ..   -G "GENERATOR STRING" # call cmake with same generator used for MEL
```
That's it! Now you can proceed to compile your project with the appropriate software. Remember, you should use the same compiler/generator that compiled MEL and **`MEL.dll` should be visible by your application (e.g. copy it to your bin location) if you built MEL as a dynamic library**.

> **Note:** If you built MEL as a static library, you will have to manually link your project against all of the external libaries MEL links against. To figure out which libraries are required, consult MEL's `CMakeLists.txt`.

### With Visual Studio

If your project is for hardware which requires MSVC, and you'd rather use Visual Studio to manage your projects, first create a new Visual Studio solution and project. Go to ``File > New > Project``. Choose **Win32 Console Application**  and give your Project and Solution a name. In the following wizard, uncheck **Precompiled Headers** (unless you know what they are and want to use them).

Right-click your project in the Solution Explorer and select **Properties**. Make the following changes/additions:

- C/C++ > General > Additional Include Directories
    - **append:** `C:\path\to\...\MEL\include;`
- Linker > General > Additional Library Directories
    - **append:** `C:\path\to\...\MEL\lib;`
- Linker > Input > Additional Dependencies
    - **append:** `MEL.lib;`

> **Note:** If you built MEL as a static library, you will have to manually link your project against all of the external libaries MEL links against. To figure out which libraries are required, consult MEL's `CMakeLists.txt`.