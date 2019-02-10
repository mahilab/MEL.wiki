> **Note:** This guide is intended for users who plan to use MEL for cross-platform development or with cross compilers (e.g. NI RT Linux compilers for myRIO and cRIO). If you are developing for hardware which runs natively on Windows (e.g. Quanser devices), you should definitely prefer Visual Studio for your IDE needs.

## Introduction

This guide will show you how to setup and use [Sublime Text](https://www.sublimetext.com/) for C/C++ and MEL development. Sublime is at its core only a text editing program, but through the addition of several plugins we can turn it into lightweight IDE (integrated development environment). 

## Requirements

One of the Sublime plugins we will use (EasyClangComplete) requires we have [Clang](https://clang.llvm.org/) installed. Download and install the correct pre-built binary for your computer from [here](http://releases.llvm.org/download.html). Make sure you select the option to `Add LLVM to the system PATH for all users`. All other options can be left at their defaults.

## Sublime Installation

1. Download [Sublime Text 3.0](https://www.sublimetext.com/3) if you don't already have it. It is paid commercial software ($80), but will remain in a fully featured evaluation mode until you finally feel guilty for free-bagging such an awesome product and decide to purchase a license.
2. Install [Package Control](https://packagecontrol.io/installation), the de facto standard for installing Sublime plugins.
3. Once Package Control is installed, press Ctrl+Shft+P in Sublime to open the Command Palette. Begin typing "install" and select "Package Control: Install Package" when it appears, then type the names of the package you want to install and press Enter when it appears to install. 

Install the following Sublime packages. You can read about each plugin by following the links.

- [Terminal](https://packagecontrol.io/packages/Terminal)
- [SideBarEnhancements](https://packagecontrol.io/packages/SideBarEnhancements)
- [SyncedSideBar](https://packagecontrol.io/packages/SyncedSideBar)
- [BracketHighlighter](https://packagecontrol.io/packages/BracketHighlighter)
- [SFTP](https://packagecontrol.io/packages/SFTP)
- [Markdown Preview](https://packagecontrol.io/packages/Markdown%20Preview)
- [Git](https://packagecontrol.io/packages/Git)
- [GitGutter](https://packagecontrol.io/packages/GitGutter)
- [C++11](https://packagecontrol.io/packages/C%2B%2B11)
- [ClangFormat](https://packagecontrol.io/packages/Clang%20Format)
- [CMake](https://packagecontrol.io/packages/CMake)
- [DoxyDoxygen](https://packagecontrol.io/packages/DoxyDoxygen)
- [EasyClangComplete](https://packagecontrol.io/packages/EasyClangComplete)

The main component here is EasyClangComplete. It automatically parses your CMakeLists.txt and then feeds Sublime with the information necessary to show linting and error information, auto completions, and more. Full documentation can be found [here](https://niosus.github.io/EasyClangComplete/).

