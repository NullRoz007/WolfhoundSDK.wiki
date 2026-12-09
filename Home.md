# WolfhoundSDK

WolfhoundSDK lets plugins hook the title's engine: replace a call, a virtual function or an import, read and write its data, find code by pattern. It's in the spirit of SKSE and CommonLibSSE for another engine: a stable plugin interface, a database of named addresses per build of the game, and a C++ library that makes hooks one line each.

It doesn't care which loader runs the title. The title can run under several compatibility layers; the SDK brings its own loader DLL and a launcher that puts it into any of them, and finds the title by its own headers. A loader that implements the [loader contract](Loader-Contract) (two functions, four for the full benefit) gets identified by name and version, and tells the SDK the exact moment the title is ready, before its first instruction runs.

## Pages

- [Getting started](Getting-Started): building, running a loader through the launcher, the files.
- [Writing a plugin](Writing-a-Plugin): the two exports, `Init`, logging, messages.
- [Hooking](Hooking): call sites, jumps, virtual functions, imports, code near the title.
- [Addresses](Addresses): offsets, named IDs, patterns; the address database and how it's made.
- [Loader contract](Loader-Contract): what a loader exports to work with the SDK; Wolfhound's implementation.
- [The title, as found so far](Reverse-Engineering-Notes): what the executable has and hasn't, and the named functions.

## Supported builds

| Executable | Build (PE timestamp) | Size of image | Database |
|---|---|---|---|
| `game_scarlett_master.exe` | `6af783d4` | `b06d000` | `data/game_scarlett_master-6af783d4.wsdb` |
