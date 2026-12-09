# Getting started

## Build

You need Visual Studio 2022 (or the Build Tools) with the C++ workload, and CMake 3.21 or later. The SDK is x64 only.

```
cmake -S . -B build -A x64
cmake --build build --config Release
ctest --test-dir build -C Release
```

The build makes `build\dist`, a folder ready to use:

```
dist\
  WolfhoundSDK-Launcher.exe
  WolfhoundSDK.dll
  Data\game_scarlett_master-6af783d4.wsdb
  Plugins\HelloTitle.dll
```

Copy it anywhere. `WolfhoundSDK.dll` finds `Data` and `Plugins` beside itself, and writes `WolfhoundSDK.log` there.

## Run

Start your loader through the launcher, with the loader's own arguments after it:

```
WolfhoundSDK-Launcher.exe C:\path\to\Wolfhound.exe
```

The launcher starts the loader suspended, loads `WolfhoundSDK.dll` into it, and lets it run. From there:

1. The SDK reads the databases in `Data`, and identifies the loader (by the [loader contract](Loader-Contract) if it implements it; otherwise by its executable's name and version).
2. It waits for the title: the loader calls it back when the title is ready (contract), or the SDK looks for the title's headers in the process and waits until its code is in place and its imports are bound.
3. It loads every DLL in `Plugins` that exports the plugin functions, in file-name order, and calls each one's `WolfhoundSDK_PluginLoad`.

A run with the example plugin, under Wolfhound:

```
[info] WolfhoundSDK: loader: Wolfhound milestone-4
[info] WolfhoundSDK: waiting for Wolfhound to say the title is ready
[info] WolfhoundSDK: game_scarlett_master build (6af783d4) at 0x140000000, ready (the loader said so)
[info] HelloTitle: Wolfhound milestone-4 runs game_scarlett_master (6af783d4) at 0x140000000; the loader implements the loader contract
[info] WolfhoundSDK: HelloTitle 1.0.0: loaded
[info] HelloTitle: the title is starting
[info] HelloTitle: the title starts thread 1 at 0x55e8b00
```

## Other ways in

The launcher is one way to get `WolfhoundSDK.dll` into the loader's process. Anything that loads a DLL works: a loader that loads it itself, an injector, a proxy DLL. Load it early, before the title is mapped, so its hooks can go in before the title runs.
