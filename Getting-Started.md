# Getting started

## Build

You need Visual Studio 2022 (or the Build Tools) with the C++ workload, and CMake 3.21 or later. The SDK is x64 only.

```
cmake -S . -B build -A x64
cmake --build build --config Release
ctest --test-dir build -C Release
```

The build makes `build\dist`, ready to copy:

```
dist\
  winmm.dll    the SDK
  Data\        game_scarlett_master-6af783d4.wsdb
  Plugins\     HelloTitle.dll, EngineThreads.dll, Profiler.dll (the examples)
```

## Install

Copy all three beside your loader's executable, and start the loader as you always do:

```
<loader folder>\
  Loader.exe (Wolfhound.exe, ...)
  winmm.dll
  Data\
  Plugins\
```

`winmm.dll` is the SDK. Windows loads it in place of its own `winmm.dll` (a program finds a DLL in its own folder first); it forwards every winmm function to the real one, then starts the SDK. That works for any loader that imports or loads `winmm.dll`. Keep only the plugins you want in `Plugins`. The log is `WolfhoundSDK.log`, beside `winmm.dll`.

- **Another winmm.dll mod already there?** Rename it to `winmm.chain.dll` and put the SDK's in its place: it forwards to `winmm.chain.dll` instead of the system's, so both run.
- **Turning the SDK off** without removing files: set `WOLFHOUNDSDK_DISABLE=1`. `winmm.dll` then only forwards.

## What happens next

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
