## Basic Setup

To get started, you will need to download two common utility programs:
- [git](https://git-scm.com/downloads) - command line source control and interface to GitHub so we can download and keep up-to-date with MEL's source code
- [CMake](https://cmake.org/download) - command line tool to generate platform, compiler, and hardware specific build files or workspaces from MEL's source code

When installing **git**, be sure to check `Use Git from the Windows Command Prompt`; all other options can be left at their default. When installing **CMake**, be sure to check the option which adds it to the `PATH` system variable. Afterwards, ensure that both programs have been added to the `PATH system variable` by opening a command prompt anywhere and attempting to run them:

```shell
C:\> git
C:\> cmake
```

If either program is not found, manually add it to the `PATH` by navigating to:
`Control Panel -> System and Security -> System -> Advanced system settings -> Environment Variables`. Under `System variables`, edit `PATH` to include the lines:
```
C:\Program Files\Git\bin
C:\Program Files\CMake\bin
```
## Hardware Specific Setup

Depending on how you use MEL, you may need to install a few additional hardware specific libraries. Note that you only need to follow steps for the hardware you plan to use.

### Quanser

**Note:** Quanser DAQs only support Windows hosts!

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

### NI myRIO


### Myo
