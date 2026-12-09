# The title, as found so far

What `game_scarlett_master.exe`, build `6af783d4`, has to work with, and what's been identified in it. Everything here was read from the executable by the tools in `tools/`, or seen at run time through a hook.

## The executable

| | |
|---|---|
| Machine | x64, not packed or encrypted |
| Image base | `0x140000000` (loaders map it there) |
| Size of image | `0xb06d000` (176 MiB) |
| Entry point | RVA `0x56a1ec8` |
| Sections | `.text` (95 MiB), `.rdata`, `.data`, `.pdata`, `.retplne`, `.tls`, `.voltbl`, `.xbld` (twice), `.reloc` |
| Functions | every one has an entry in `.pdata` (its start and end) |
| Relocations | 598,282; 529,045 of them are pointers to code from data |
| Imports | 587 functions from about 60 DLLs (`data/*.wsdb`) |

## What isn't there

- **RTTI for the engine.** The executable has 98 RTTI class descriptors, all from the Xbox services library (`xbox::services`, `std` streams). The engine is built without RTTI, so its classes' vtables have no names: they're found (runs of code pointers in `.rdata`, `tools/tables.py`), but not named.
- **Names.** It's a release build with few strings: 4,736 strings of 8 or more characters in `.rdata`, almost none of them engine names.
- **Script-command registration in a recognisable shape.** Neither (hash, handler) call sites (`tools/callsites.py`) nor (hash, handler) tables (`tools/tables.py`, strides 16, 24, 32) turn up. The script interface is registered some other way, still to be found.

So engine functions are named one at a time, from evidence: a hook on an import that shows who calls it, a string that a function uses, a vtable slot that a known function calls.

## Named so far

| Name | RVA | How it was found |
|---|---|---|
| `EngineThreadStart` | `0x2215ea0` | The start routine `CreateThread` is given for the engine's threads: 49 of the first 50 threads the title creates (the HelloTitle example's import hook) |

## Ways forward

- **Imports as a map of the engine.** Each import's callers (`call [rip+x]` sites that read its slot) are the engine's platform layer: its allocator around `xmem.dll`, its renderer around `d3d12_xs.dll`, its file system around the file APIs and DirectStorage. A tool that lists each import's callers, and their callers, is the next step.
- **Thread start routines.** `EngineThreadStart`'s argument is the engine's own thread object; its fields name the function each thread runs.
- **Vtables by their functions.** A vtable whose functions call known functions can be named by them; vtables are bounded where a run of code pointers meets a pointer that isn't code.
