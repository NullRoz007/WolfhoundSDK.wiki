# Writing a plugin

A plugin is a DLL in `Plugins` that exports two functions. Link `WolfhoundSDK.lib` and include `WolfhoundSDK/SDK.h`.

```cpp
#include "WolfhoundSDK/SDK.h"

extern "C" __declspec(dllexport) int WolfhoundSDK_PluginQuery(WolfhoundSDK_PluginInfo *info) {
  *info = {WOLFHOUNDSDK_INTERFACE_VERSION, "MyPlugin", "1.0.0"};
  return 1;   // 0: don't load me
}

extern "C" __declspec(dllexport) int WolfhoundSDK_PluginLoad(const WolfhoundSDK_Interface *sdk) {
  if(!WolfhoundSDK::Init(sdk, "MyPlugin")) return 0;
  // install hooks here: the title hasn't run yet (see "When" below)
  return 1;   // 0: I failed
}
```

With CMake:

```cmake
add_library(MyPlugin SHARED MyPlugin.cpp)
target_link_libraries(MyPlugin PRIVATE WolfhoundSDK)
```

## What the SDK tells you

| Call | What |
|---|---|
| `WolfhoundSDK::LoaderName()`, `LoaderVersion()` | The loader running the title: "Wolfhound", "milestone-4". From the [loader contract](Loader-Contract), or the loader's executable name and file version if it doesn't implement it; "unknown" if neither |
| `WolfhoundSDK::LoaderCooperates()` | Whether the loader implements the contract |
| `WolfhoundSDK::TitleBase()`, `TitleSize()` | Where the title is mapped |
| `WolfhoundSDK::TitleBuild()`, `TitleName()` | Which build it is: its PE timestamp (`0x6af783d4`), its executable's name |
| `WolfhoundSDK::Info/Warn/Error(format, ...)` | A line in `WolfhoundSDK.log`, with your plugin's name; `std::format` syntax |
| `WolfhoundSDK::Listen(listener, context)` | Messages: `WOLFHOUNDSDK_ALL_LOADED` (every plugin is loaded), `WOLFHOUNDSDK_TITLE_STARTING` (the title is about to run) |

## When your code runs

`WolfhoundSDK_PluginLoad` is called once the title is mapped and its imports are bound.

- **Under a loader that implements the contract** (Wolfhound does), that's exactly before the title's first instruction (its TLS callbacks, then its entry point): every hook you install is in place for all of the title's code.
- **Under any other loader**, the SDK watches for that moment from its own thread, and is usually there before the title starts; but it can't promise it. Hooks on code the title runs only at start-up (its initialisation) may miss their first calls. Hooks on code it runs every frame won't.

## Compatibility

The interface is a C table with a version and a size, so a plugin built with any compiler works. A plugin built against an older interface version works with a newer SDK; one built against a newer version than the SDK's is refused, and the log says so.

Each plugin links its own copy of the library; the shared state (the title, the databases, the code memory near the title, the log) is the SDK DLL's, reached through the interface.
