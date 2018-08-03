## Required Setup

To get started, you will need to download two common utility programs:
- [git](https://git-scm.com/downloads) - command line source control and interface to GitHub so we can download and keep up-to-date with MEL's source code
- [CMake](https://cmake.org/download) - command line tool to generate platform, compiler, and hardware specific build files or workspaces from MEL's source code

When installing **git**, be sure to check `Use Git from the Windows Command Prompt`; all other options can be left at their default. When installing **CMake**, be sure to check the option which adds it to the `PATH` system variable. Afterwards, ensure that both programs have been added to the `PATH` system variable by opening a terminal anywhere and attempting to run them:

```shell
> git
> cmake
```

If either program is not found, manually add it to the `PATH` by navigating to:
`Control Panel -> System and Security -> System -> Advanced system settings -> Environment Variables`. Under `System variables`, edit `PATH` to include the lines:
```
C:\Program Files\Git\bin
C:\Program Files\CMake\bin
```
## Hardware Specific Setup

Depending on how you use MEL, you will likely need to install a few additional hardware specific libraries. Note that you only need to follow steps for the hardware you plan to use.

### Quanser DAQs (Q8-USB, Q2-USB, QPIDe)

> **Note:** Quanser DAQs only support Windows hosts!

To use MEL with Quanser hardware (e.g. Q8 USB, Q2 USB, QPID, etc.), you must have the QUARC software installed. While MEL does not require most of QUARC's features (i.e. MATLAB/Simulink support), it does require that the necessary device drivers are installed and that the QUARC C/C++ headers and static libraries are available. Currently, installing all of QUARC is the only way to ensure this.

You will first need to download and install [Microsoft Visual Studio](https://www.visualstudio.com/) which comes with the MSVC C++ compiler. QUARC's static libraries were built using this compiler, so **the MSVC compiler must be used when building MEL for Quanser hardware**.

Next, install QUARC using the installation disc or files supplied with your Quanser hardware. Note that MEL Quanser support has no dependency on MATLAB/Simulink, but QUARC may require that they are installed to successfully complete its own installation.

After installing QUARC, ensure that it's C/C++ headers and static libraries are located in the following locations:
```shell
C:/Program Files/Quanser/QUARC/include      # header files
C:/Program Files/Quanser/QUARC/lib/windows  # 32-bit libraries
C:/Program Files/Quanser/QUARC/lib/win64    # 64-bit libraries
```
You may also want to ensure that your Quanser hardware is successfully recognized by Windows by checking for its existence in `Device Manager` when it is plugged in and powered on.

>**Note:** If you prefer to install QUARC elsewhere, make sure you update the expected path at the top of MEL's [CMakeLists.txt](https://github.com/epezent/MEL/blob/master/CMakeLists.txt).

### National Instruments RT Linux Embedded Devices (myRIO, cRIO)

To use MEL with National Instruments embedded devices running real-time Linux, you will need the appropriate cross-compiler from NI and a few utility programs to aid in the deployment process. In a nutshell, code is written on a *host* development computer (Windows or Linux) and then compiled to a binary library or executable using NI's cross compiler. This binary is not executed on the *host*, but is instead transfered to the *target* NI device using SSH/SFTP protocols, where finally it can be executed.

First you will need download the correct cross compiler:

Host | x64 (cRIO) | ARM (myRIO)
:---:|:---:|:---:
Windows | [Download](http://www.ni.com/download/labview-real-time-module-2017/6762/en/) | [Download](http://www.ni.com/download/labview-real-time-module-2017/6761/en/)
Linux | [Download](http://www.ni.com/download/labview-real-time-module-2017/6763/en/) | [Download](http://www.ni.com/download/labview-real-time-module-2017/6760/en/)

MEL expects the compilers to be saved in `C:/dev/nirlt-linux-x64` or `C:/dev/nirlt-linux-arm`, both of which should contain `sysroots/`, `relocate_sdk.py`, etc.

>**Note:** If you prefer to save the compilers elsewhere, make sure you update the expected path at the top of MEL's [CMakeLists.txt](https://github.com/epezent/MEL/blob/master/CMakeLists.txt).

You will also need a CMake compatible build system for the GNU-based cross compiler, the two most popular being [Make](https://www.gnu.org/software/make/) and [Ninja](https://ninja-build.org/). `Make` comes pre-installed on most Linux distros, so you should be able to skip this step if your host system is Linux based. For Windows, the easiest solution is to use Ninja:

**Ninja** - [Download](https://github.com/ninja-build/ninja/releases)

You can save `ninja.exe` wherever you like, just make sure its location is added to the `PATH` system variable as previously described.

> **Note:** Windows does not come with `Make` pre-installed, but it can be acquired by downloading a GNU based compiler such as [MinGW](http://www.mingw.org/) or [MinGW-w64](https://mingw-w64.org/doku.php). The tool will be found in the compiler's `bin` folder as `mingw32-make.exe` instead of the expected `make.exe`. You can create a copy named `make.exe` and ensure it is added to the `PATH` system variable if you really want to use `Make` instead of `Ninja`.

Finally, you will need SFTP and SSH clients for you host platform. The SFTP client will allow you to transfer binaries and files from the host to the NI target, while the SSH client will allow you to open a terminal into the target from the host. On Windows, the two best options are [WinSCP](https://winscp.net) for SFTP and [PuTTY](https://www.putty.org/) for SSH:

**WinSCP** - [Download](https://winscp.net/eng/download.php)

**PuTTY** - [Download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

Install both programs using the provided installers and default options.

### Myo

If you plan to use MEL support for Thalmic Lab's Myo armband, you will need to download the Myo Connect application and SDK for your platform:

**Myo** - [Download](https://developer.thalmic.com/downloads)

Install Myo Connect and run through the initial setup. Finally, save the SDK files to `C:/dev/myo-sdk-win-0.9.0`.

>**Note:** If you prefer to save the SDK elsewhere, make sure you update the expected path at the top of MEL's [CMakeLists.txt](https://github.com/epezent/MEL/blob/master/CMakeLists.txt). Also be aware that the Myo SDK is dynamically linked, meaning you will have to make `myo32.dll` or `myo64.dll` accessible by you MEL driven applications if you compile for it.

## External Utilities

MEL comes with Python and C# bindings for it's high-level communication classes, MELShare and MELNet. It also comes with an awesome real-time scoping application MELScope, which requires Python and PyQt to build from source. For Python/MELScope installation requirements, go [here](https://github.com/epezent/MEL/tree/master/melscope). For C# (e.g. if using [Unity Engine](https://unity3d.com/) for visualizations), you should be able to use [Visual Studio](https://www.visualstudio.com/) or [MonoDevelop](http://www.monodevelop.com/) as is.
