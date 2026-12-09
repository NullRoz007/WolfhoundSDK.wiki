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
| `InitGraphics` | `0x2478440` | Registers the window class, creates and shows the window, then creates the D3D12 device: the only caller of `D3D12XboxCreateDevice` |
| `ReserveAddressSpace64K` | `0x2216390` | `XMemVirtualAlloc(NULL, size, MEM_RESERVE` with 64 KiB pages, attributes `0x21`, read-write`)`; breaks into the debugger on failure |
| `StreamPagerFlush` | `0xf2c470` | Maps a batch of streamed pages in the pager's CPU window (`XMemMapPhysicalPagesScatter`), then in its GPU window (command-queue slot 31, `CopyPageMappingsBatchX`, called at vtable offset `0xf8`) |
| `WorkerPoolThread` | `0x221c1f0` | The function 16 engine threads run, each with its own argument and a 0x57800-byte stack: a worker pool |

## The engine's threads

`EngineThreadStart(record)` runs every engine thread. Its argument is a record:

| Offset | What |
|---|---|
| `+0x00` | the thread's function |
| `+0x08` | its argument (`function(argument)`) |
| `+0x10` | stored in the thread's TLS block at `+0x410` before the function runs; 0 for every thread seen so far |

The routine also calls `0x43a42e0` before the function, and three functions after it (`0x4de8620`, `0x22160b0`, `0x2216160`): per-thread setup and teardown, still unnamed.

The engine's threads at start-up, from the `EngineThreads` example plugin (hooks the `CreateThread` import and reads each record):

| Function | Threads | Stack | Argument |
|---|---|---|---|
| `0x221c1f0` (`WorkerPoolThread`) | 16 | `0x57800` | a per-thread object |
| `0x43c4140` | 5 | `0x57800` | its index, 0 to 4 |
| `0x2217090` | 4 | `0xc000` | consecutive 0x38-byte objects |
| `0x25785c0` | 4 | `0x40000` | a per-thread object |
| `0x2218c60` | 2 | `0x10000` | a per-thread object |
| `0x2481e90` | 1 | `0x8000` | a global (beside `InitGraphics`) |
| `0x3da3d60` | 1 | `0x89800` | none |
| `0x2215a60`, `0x23cefb0`, `0x2592c40`, `0x25a56f0`, `0x2a8b060`, `0x2a8b700`, `0x3a1a180`, `0x3a1a500`, `0x41ea2b0`, `0x41eb4f0`, `0x41ec190`, `0x41f18b0`, `0x43adc30`, `0x442fa80`, `0x5b6bf10`, `0x5b94c00`, `0x5c60800` | 1 each | various | |

The engine doesn't name its threads in this build (no thread-naming import).

## Tools

| Tool | What it does |
|---|---|
| `tools/gen_db.py` | Builds a build's address database |
| `tools/rtti.py` | RTTI classes and their vtables |
| `tools/xrefs.py` | Every use of every import (calls, jumps, loads of its slot, and calls through the import thunks), with the function each is in |
| `tools/disasm.py` | A function's disassembly (capstone), with import slots, thunks, named functions and strings labelled |
| `tools/leas.py` | Functions that take the addresses of many functions: registration code and static initialisers |
| `tools/tables.py`, `tools/callsites.py` | Tables and call sites of a (hash, handler) shape |

## Ways forward

- **Imports as a map of the engine.** `tools/xrefs.py` lists the callers of every import: 39,909 uses of 587 imports. Wrappers around one import (the allocator around `xmem.dll`, the file system around the file APIs and DirectStorage) can be named from them, as `InitGraphics` and `StreamPagerFlush` were.
- **Thread functions.** Each thread's function is the top of one engine system; what each calls names it.
- **The script commands.** Not registered in any shape found so far: neither (hash, handler) call sites nor tables. The functions with the most function addresses (`tools/leas.py`) are static initialisers that fill global slots with a default function. The script files' own lists of the commands they use are the next lead.
- **Vtables by their functions.** A vtable whose functions call known functions can be named by them; vtables are bounded where a run of code pointers meets a pointer that isn't code.

## Scripts

All names below are in the build's database (`tools/named.txt` says how each was found).

### Script threads

The engine runs its story scripts as threads in a pool:

- `ScriptThreadPool`: a pointer to an array of thread objects, with `ScriptThreadPoolCount` (16 bits) holding its length. The pool grows in 16-slot steps.
- A thread object is `0x590` bytes, with vtable `ScriptThreadVtable`:

  | Offset | Holds |
  |---|---|
  | `+0x270` | its program (the program's 32-bit hash at `+0x10` of it) |
  | `+0x344` | a state byte: 2 running; 4, 5 or 6 finished; 7 being torn down |
  | `+0x348` | its id, 0 for a free slot |

- `ScriptThreadById` looks a thread up by its id, and `StartScriptThread` starts one.
- The crash log keeps its own list of running threads (`ScriptThreadLog`: `{id, hash, start time}` entries, with a count), plus `CurrentScriptProgram`.

The `ScriptThreads` example lists the live threads every 10 seconds, reading only.

### The VM

`ScriptVM` is a threaded bytecode interpreter of 530 opcodes:

- Its argument is a context: `+0x10` is 1 while it runs, and `+0x48` points to the current frame, whose first qword is the program counter.
- An instruction is a 16-bit opcode followed by its operands. Both are stored scrambled:
  - an opcode decodes as `(raw * 0x3315) & 0xffff`;
  - operands are XORed with `ScriptVMOperandKey`, then multiplied and shuffled.
- Each handler ends by decoding the next opcode and jumping through `ScriptVMHandlers[opcode]` (530 entries, 487 distinct handlers).
- `ScriptVMEnter` makes the context current (the engine's per-thread block, `+0x1478`) and calls `ScriptVMThunk` (a jump to `ScriptVM`).

Per-entity scripts reach it from `RunEntityScriptProgram`. The `ScriptProfile` example found that path by sampling stacks.
