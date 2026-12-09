# Hooking

The title is native x64 code, so a hook is a write: a branch's target, a vtable's pointer, an import's slot. `WolfhoundSDK/Hooks.h` does each in one call, and returns what was there, so your hook can call on to the original.

## Call sites and jumps

```cpp
// A call the title makes, at an address you found (by name, pattern or offset):
using Fn = int (*)(void *self, int arg);
static Fn original;
static int MyHook(void *self, int arg) {
  // before
  int r = original(self, arg);
  // after
  return r;
}

uintptr_t site = REL::ID("SomeCallSite").address();
original = (Fn)Hook::WriteCall(site, Hook::Address(&MyHook));
```

`WriteCall` takes a `call rel32` (`E8`) or a `call [rip+x]` (`FF 15`); `WriteJump` takes a `jmp rel32` (`E9`) or a `jmp [rip+x]` (`FF 25`). A rel32 branch reaches 2 GiB: when your function is further than that from the title (it usually is: your DLL is loaded far away), the SDK writes a small thunk in memory near the title that jumps to it. For `[rip+x]` forms the SDK replaces the pointer the instruction reads, which has no reach limit.

A call-site hook changes one call. To change every call of a function, hook each site, or hook the function's own entry (a detour, which needs the instructions it overwrites moved, and is planned for a later version).

## Virtual functions

```cpp
uintptr_t vtable = REL::ID("SomeClassVtable").address();
original = (Fn)Hook::WriteVFunc(vtable, 5, Hook::Address(&MyHook));   // slot 5
```

Every object of the class sees it at once: objects point at the class's vtable.

## Imports

Every function the title imports from a DLL has a slot in its import address table, and the database names each slot `dll!function` (or `dll!#ordinal`). Replacing the slot catches every call the title makes to that function, from anywhere in its code:

```cpp
using CreateThreadFn = HANDLE(WINAPI *)(LPSECURITY_ATTRIBUTES, SIZE_T, LPTHREAD_START_ROUTINE, LPVOID, DWORD, LPDWORD);
static CreateThreadFn original;
original = (CreateThreadFn)Hook::WriteImport("api-ms-win-core-processthreads-l1-1-0.dll!CreateThread",
                                             Hook::Address(&MyCreateThread));
```

That's the engine's whole view of its platform: memory (`xmem.dll`), graphics (`d3d12_xs.dll`), files, threads, audio, the network. The title's build `6af783d4` imports 587 functions from 60-odd DLLs; `data/*.wsdb` lists them. (Under a compatibility layer, the slot holds whatever the loader bound it to; your hook calls that.)

## Writing memory, and code of your own

- `REL::SafeWrite(address, value)` writes the title's memory whatever its protection, and flushes the instruction cache.
- `Hook::AllocateNear(bytes)` gives executable memory within 2 GiB of the title, for thunks and code of your own that the title's rel32 branches must reach.
