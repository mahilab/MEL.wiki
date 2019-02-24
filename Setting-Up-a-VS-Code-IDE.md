So far you have successfully built and installed MEL, perhaps run some of its examples, or even created your own CMake project and built it from the command line. You may be wondering now how you will actually write code. For MEL based projects, we recommend using a lightweight text editor over full blown IDEs like Visual Studio or Eclipse. While these IDEs provide a number of features which are undoubtedly useful, it's is unlikely that you will benefit from the added complexity. Furthermore, it is very easy for your projects to become tightly integrated with the IDE itself, making future migrations difficult.

We recommend using [Visual Studio Code](https://code.visualstudio.com/) (not to be confused with [Visual Studio](https://visualstudio.microsoft.com/) proper). VS Code is similar to text editors like Sublime and Atom, but provides a number of features and extensions which make it well suited for small scale CMake based C++ development. 

Start by downloading [VS Code](https://code.visualstudio.com/):

```shell
> choco install vscode    # this one may take a bit, be patient
```

Go ahead and download the [Ninja](https://ninja-build.org/) too if you don't already have it. This will make the integrated CMake experience better later on when we install the CMake Tools extension.

```shell
> choco install ninja
```

Now open VS Code! We recommended watching these [introductory videos](https://code.visualstudio.com/docs/getstarted/introvideos) before continuing.

### Required Extensions

There are three extensions you will need:

1. **C/C++** - Extension from Microsoft offering code completion, IntelliSense, debuging, etc. ([documentation](https://code.visualstudio.com/docs/languages/cpp))
2. **CMake Tools** - Extension which integrates CMake with VS Code and C/C++ extension ([documentation](https://vector-of-bool.github.io/docs/vscode-cmake-tools/index.html#))
3. **CMake** - A simple syntax highlighter for CMake files

[[images/vs_code_ex.png|height = 150px]]

You may also choose to install a new theme. Good options include Dracula Official, One Dark Pro, and Material Theme.

### MEL Template Usage

The [MEL template](https://github.com/mahilab/MEL/tree/master/template) is already configured to work with VS Code and the installed extensions. Make a local copy of the template anywhere you like and open the folder in VS Code. The main areas of interest are:

[[images/vs_code.png]]

- **CMake Tools** - A sidebar badge for the extension from which you can Configure, Build, Clean, etc. your project.
- **Variant** - The [CMake Tools Variant](https://vector-of-bool.github.io/docs/vscode-cmake-tools/variants.html) currently selected.  Controls what configuration options are passed to CMake. Click to choose other options. The template defines two variants by default: 
    - **Release** - the binaries are optimized for size and speed
    - **Debug** - the binaries are not optimized and include embedded Debugging information
- **Kit** - The [CMake Tools Kit](https://vector-of-bool.github.io/docs/vscode-cmake-tools/kits.html) currently selected. Controls which compiler or toolchain CMake is told to generate files for. Click to choose other options. The template defines four kits:
    - **msvc-x86** - uses MSVC 32-bit compiler 
    - **msvc-x64** - uses MSVC 64-bit compiler
    - **nilrt-arm** - uses NI LRT ARM cross compiler (for myRIO users)
    - **nilrt-x64** - uses NI LRT x64 cross compiler (for cRIO users)
- **Build** - Builds a selected target ([all] by default, but could be a single lib/exe if your project defines multiple targets)
- **Debug** - Debugs a selected target displaying pertinent info in the Debug sidebar on the left (Bug Icon). You'll want to have the Debug Variant selected when debugging.

The template Variants and Kits are defined in two files in the `.vscode` folder: `cmake-kits.json` and `cmake-variants.yaml`. We don't recommend you change the Kits, but feel free to expand the Variants as your CMake project options grow.

You're now ready to start developing MEL based apps! From VS Code you have everything at your fingertips, and should no longer have to execute CMake commands from the terminal. Finally note that a handful of useful CMake Tools commands can be accessed via the command palette with Ctrl+Shift+P and by typing "cmake".

### Note to NI LRT Users

Cross-comping for NI LRT with VS Code is pretty good, but not quite as good as when compiling naively for Windows. For one, you will not be able to debug the app since it's running remotely (though it [may actually be possible](https://medium.com/@spe_/debugging-c-c-programs-remotely-using-visual-studio-code-and-gdbserver-559d3434fb78) with some determination). Second, CMake Tools does not yet provide the Microsoft C/C++ extension with information about our toolchain, particularly where the STL headers are located, and you may notice green squigglies under some of your includes. Hopefully this will be [fixed soon](https://github.com/vector-of-bool/vscode-cmake-tools/pull/636). That said, VS Code still does a pretty good job providing auto-completions, and errors will still be highlighted after an unsuccessful compilation. 

NI LRT users will be happy to know that VS Code has a built in terminal (which uses PowerShell under the hood), so you can use SSH/SFTP to interact with your myRIO or cRIO directly from the IDE. You can even have a split side-by-side view, one for SSH and one for SFTP:

[[images/vs_code_terminal.PNG]]


#### Next: [Checkout MEL Examples](https://github.com/mahilab/MEL/tree/master/examples)