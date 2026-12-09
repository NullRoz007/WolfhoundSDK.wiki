# The loader contract

A loader is whatever runs the title on the PC: Wolfhound, or another compatibility layer. The SDK works with any of them. A loader that implements this contract gets three things: plugins and logs see its name and version; the SDK finds the title at once; and plugins' hooks are installed exactly before the title's first instruction.

The contract is four C functions, exported from any module of the loader's process (its executable is the usual place). All are optional; `WolfhoundSDK_LoaderName` is what makes a loader "cooperating". The header is `include/WolfhoundSDK/LoaderAPI.h`.

```c
// The loader's name and version, UTF-8, alive as long as the process.
const char *WolfhoundSDK_LoaderName(void);      // "Wolfhound"
const char *WolfhoundSDK_LoaderVersion(void);   // "milestone-4", "1.2.0", any string

// Where the title is mapped: nonzero once it is (and base and size filled in), 0 before.
int WolfhoundSDK_TitleImage(void **base, size_t *size);

// Call callback(base, size, context) once, when the title is mapped and its
// imports bound, before any of its code runs (its TLS callbacks and entry
// point), and don't start the title until it returns. 0 if that moment has
// passed: the callback won't be called.
typedef void (*WolfhoundSDK_TitleCallback)(void *base, size_t size, void *context);
int WolfhoundSDK_OnTitleReady(WolfhoundSDK_TitleCallback callback, void *context);
```

The SDK looks through every module in the process for `WolfhoundSDK_LoaderName` and takes the others from the same module.

## Without the contract

The SDK still identifies the loader, less exactly: its name is the process executable's file name ("OtherLoader" for `OtherLoader.exe`), and its version is the executable's file version resource, or "unknown". `WolfhoundSDK::LoaderCooperates()` is false. The title is found by its headers (a PE image whose timestamp and size match a build in `Data`), and the moment it's ready is watched for.

## Implementing it

Wolfhound's implementation (`Wolfhound/src/HLE/Sdk.cpp`) is about fifty lines:

```cpp
extern "C" __declspec(dllexport) const char *WolfhoundSDK_LoaderName() { return "Wolfhound"; }
extern "C" __declspec(dllexport) const char *WolfhoundSDK_LoaderVersion() { return VERSION; }

extern "C" __declspec(dllexport) int WolfhoundSDK_TitleImage(void **base, size_t *size) {
  std::lock_guard<std::mutex> hold(lock);
  if(!titleBase) return 0;
  if(base) *base = titleBase;
  if(size) *size = titleSize;
  return 1;
}

extern "C" __declspec(dllexport) int WolfhoundSDK_OnTitleReady(TitleCallback callback, void *context) {
  std::lock_guard<std::mutex> hold(lock);
  if(!callback || started) return 0;
  waiting.push_back({callback, context});
  return 1;
}
```

and one call in its start-up, after the title is mapped, bound and protected and before its TLS callbacks run:

```cpp
  HLE::SdkTitleReady(peMapper.mappedBase, peMapper.mappedSize);   // calls the waiting callbacks
  peMapper.RunTlsCallbacks();
  ...
  peMapper.StartImage();
```

Exporting from an executable works like exporting from a DLL (`__declspec(dllexport)`); `GetProcAddress` on the executable's module finds them.
