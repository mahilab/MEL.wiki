So far you have successfully built and installed MEL, perhaps run some of its examples, or even created your own CMake project and built it from the command line. You may be wondering now how you will actually write code. For MEL based projects, we recommend using a lightweight text editor over full blown IDEs like Visual Studio or Eclipse. While these IDEs provide a number of features which are undoubtedly useful, it's is unlikely that you will benefit from the added complexity. Furthermore, it is very easy for your projects to become tightly integrated with the IDE itself, making future migrations difficult.

We recommend using [Visual Studio Code](https://code.visualstudio.com/) (not to be confused with [Visual Studio](https://visualstudio.microsoft.com/) proper). VS Code is similar to text editors like Sublime and Atom, but provides a number of features and extensions which make it well suited for small scale CMake based C++ development. 

Start by downloading [VS Code](https://code.visualstudio.com/):

```shell
> choco install vscode    # this one may take a bit, be patient
```

o ahead and download the [Ninja](https://ninja-build.org/) too. This will make the integrated CMake experience better later on.

```shell
> choco install ninja
```

Now open VS Code! We recommended watching these [introductory videos](https://code.visualstudio.com/docs/getstarted/introvideos) before continuing here.

### Required Extensions