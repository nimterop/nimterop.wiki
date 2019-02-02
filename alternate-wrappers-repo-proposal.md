- User adds nimterop as a requirement in nimble file
- User creates his nim code

```nim
import nimterop/cimport    # Pull in nimterop

cRequire("soloud")         # Instructs nimterop to download and import specified wrapper

callProcFromWrappedCLib()
```

- `cRequire()` does the following steps

```nim
const defaultWrapperInstallPath = "/some/path/tbd"   # Should be added to nim/nimble search path

macro cRequire(wrapper: static string): untyped =
  gitPull("https://github.com/nimterop/wrappers", defaultWrapperInstallPath/wrapper, &"src/wrappers/{wrapper}/*")

  result.add parseStmt(&"import {wrapper}/src/wrappers/{wrapper}")
```

`cRequire()` can include some additional flags like git tag/version/hash which can be forwarded to `gitPull()` and also custom directory to put the wrapper in case user wants to check-in.

Pros:
- No need to specify wrappers as nimble dependency
- No extra binary required
- Leverage existing code in cimport.nim including download, caching, paths, etc.
- Removes any nimble dependencies on wrappers
- Wrapper can be global or local
- No need to download other wrappers, even if small
- Already have an established repo nimterop/nimterop that contains all code, wrappers can just be standalone

I am not aware of what other things brew does but feel this should be good enough for the near term. Functionality can always added into cimport or other modules, or be split out into nimwrap if warranted later. If that happens, nimterop can depend on wrappers and pull it in for backwards compatibility.