One Detours DLL that hooks any x64 program at the addresses pbeta found. No addresses in your code, and for
logging or short-circuiting a function, no code at all. Full reference:
[harness/host/README.md](https://github.com/ryancole/permanent-beta/blob/master/harness/host/README.md).

```
pbeta repair ...          ->  repaired hook manifests (one per build)
pbeta host-config ...     ->  pbeta-host.toml
pbeta-launch pbeta-host.toml app.exe
```

On load, `pbeta-host.dll` hashes the exe it's in and attaches only the hooks listed for that build, each after its
pattern matches. A build the config doesn't list gets no hooks. A hook in review stays listed for the build where it
was verified, so it's never attached in the new one.

Build it with `pwsh harness/host/build.ps1` ([[Installation]]).

## Configure

```powershell
pbeta host-config --hooks hooks.toml --hooks hooks.new.toml --analysis old.json --analysis new.json --out pbeta-host.toml
```

Pass every manifest of the release line. `--analysis` (from `analyze --pdb`) supplies PDB signatures for hooks
without a `prototype`, so their arguments can be decoded.

## Actions

Set with each hook's `detour` ([[Hook Manifest]]), then run `host-config` again:

| `detour` | On each call |
|---|---|
| `log` (or none) | Logs the arguments and result; the original runs. |
| `skip` | Logs the call; returns 0 without running the original. |
| `return <n>` | Logs the call; returns `n` without running the original (integer or pointer results). |
| `<file.dll>!<export>` | Your handler runs instead. The path is relative to the config's folder. |

Built-in actions work for any prototype up to 12 parameters, except variadic functions, and up to 64 hooks per
process (handlers don't count).

## Handlers

A handler is only the function body:

```cpp
#include <pbeta_handler.h>

PBETA_HOOK(int, SaveDocument, (Doc* doc, const wchar_t* path)) {
    pbeta_log("saving %ls", path);
    return PBETA_ORIGINAL(SaveDocument)(doc, path);
}
```

The prototype must match the hooked function exactly, and nothing checks it at load, so let pbeta write the
declarations:

```powershell
pbeta handler-stubs --hooks hooks.toml --hooks hooks.new.toml --analysis new.json --out handlers.cpp
cl /LD /I<repo>\target\host\include handlers.cpp
```

Each stub calls the original, so the DLL compiles and changes nothing until you edit a body. `handler-stubs` won't
overwrite a file without `--force`.

## Run

```powershell
pbeta-launch [--log <file>] pbeta-host.toml app.exe [app args...]
```

The app starts suspended with the host in its import table, so hooks attach before its own code runs. The log
defaults to `pbeta-host.log` next to the config. `PBETA_HOST_CONFIG` and `PBETA_HOST_LOG` set the same paths when
the host is loaded some other way.

## Limits

- x64 only. Attaching to a running process isn't built.
- The log is plain text, unbuffered: very hot functions slow the program.
