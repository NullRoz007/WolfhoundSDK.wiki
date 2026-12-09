# Addresses

Three ways to name a place in the title, from most to least robust across builds:

| | Use | Survives a new build? |
|---|---|---|
| `REL::ID("name")` | A name from the build's database | Yes, once the database for the new build has it |
| `REL::FindPattern("48 8B ?? E8")` | A byte pattern in the title's code | Usually, if the pattern avoids addresses and offsets |
| `REL::Offset(0x2215ea0)` | An offset from the title's base (RVA) | No: offsets move with every build |

```cpp
REL::Relocation<int (*)(int)> fn{REL::ID("SomeFunction")};
int r = fn(5);

if(auto at = REL::FindPattern("48 89 5C 24 ?? 57 48 83 EC 20 8B FA")) { ... }

uintptr_t target = REL::FollowRel32(callSite);   // where a call or jump at callSite goes
```

`REL::ID(...).valid()` is false when this build's database doesn't have the name; check it before hooking.

## The address database

`data/<executable>-<timestamp>.wsdb` is a text file, one per build of the title. The SDK picks the one whose timestamp and size of image match the title it finds in the process.

```
build game_scarlett_master 6af783d4 b06d000
entry TitleEntry 56a1ec8
readycode 56a1ec8 4883ec28e80b0000004883c428e97afe
readyimport 6793490 6794908
tls TlsCallback0 55dd4f4
import api-ms-win-core-processthreads-l1-1-0.dll!CreateThread 67934a0
vtable .?AUXblContext@@ 5f43488
function EngineThreadStart 2215ea0
```

| Kind | What | Name |
|---|---|---|
| `entry` | The title's entry point | `TitleEntry` |
| `tls` | Its TLS callbacks | `TlsCallback0`... |
| `import` | An import's address-table slot | `dll!function`, `dll!#ordinal` |
| `vtable` | A class's vtable, from RTTI | the decorated class name |
| `function` | An engine function identified by hand | a descriptive name |
| `readycode`, `readyimport` | How the SDK tells the title is ready to hook (not names) | |

Names are what plugins use, so they don't change once published; a later build's database gives the same names new offsets.

## How a database is made

`tools/gen_db.py <exe> <out-dir>` reads the title's executable and writes its database:

- the entry point, the TLS callbacks and the import table, from the PE headers;
- vtables from MSVC's RTTI (`tools/rtti.py`): each Complete Object Locator, and the vtable that points at it;
- `function` entries from `tools/named.txt`, the hand-kept list of identified engine functions, each with a note of how it was found.

Other tools look for more: `tools/tables.py` finds tables of code pointers through the relocations, `tools/callsites.py` finds registration-shaped call sites. What they find goes into `named.txt` once it's understood. See [the title, as found so far](Reverse-Engineering-Notes).
