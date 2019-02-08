### Myo

If you plan to use MEL support for Thalmic Lab's Myo armband, you will need to download the Myo Connect application and SDK for your platform:

**Myo** - [Download](https://developer.thalmic.com/downloads)

Install Myo Connect and run through the initial setup. Finally, save the SDK files to `C:/dev/myo-sdk-win-0.9.0`.

>**Note:** If you prefer to save the SDK elsewhere, make sure you update the expected path at the top of MEL's [CMakeLists.txt](https://github.com/epezent/MEL/blob/master/CMakeLists.txt).

When you use CMake to generate MEL's build files, you must specific the `MYO` option. For example:

```shell
cmake .. -G "Visual Studio 15 2017 Win64" -DQUANSER=ON -DMYO=ON
```

Finally, be aware that the Myo SDK is dynamically linked, meaning you will have to make `myo32.dll` or `myo64.dll` accessible by you MEL driven applications if you compile for it (e.g. copy it to the same location as your program executable).