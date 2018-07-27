# MEL Wiki and How-To Guide

This guide will walk you through everything you need to know about setting up and using MEL. It has been intentionally written for MEL's target audience of academics who may be unfamiliar with scary things like C++, building from source, cross-compilers, git, etc, so  The guide assumes a Windows development environment, but the steps should more or less translate to other platforms without much headache.

## Basic Setup

To get started, you will need to download two common utility programs:
- [git](https://git-scm.com/downloads) - command line source control and interface to GitHub so we can download and keep up-to-date with MEL's source code
- [CMake](https://cmake.org/download) - command line tool to generate platform, compiler, and hardware specific build files or workspaces from MEL's source code

Use the default settings for both installers. Ensure that both programs have been added to the `PATH system variable` by opening a command prompt anywhere and attempting to run them:

```shell
git
cmake
```

If either program is not found, manually add it to the `PATH` by navigating to:
`Control Panel -> System and Security -> System -> Advanced system settings -> Environment Variables`. Under `System variables`, edit `PATH` to include:

```
C:\Program Files\Git\bin
C:\Program Files\CMake\bin
```

## Hardware Specific Setup

- [[Quanser|Quanser Setup]]
- [[NI myRIO|NI myRIO Setup]]
