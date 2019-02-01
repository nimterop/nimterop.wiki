# design doc for nimterop/wrappers repos

docs for this proposal updated regularly here: https://github.com/nimterop/wrappers

## terminology:
* library: a foreign library `foo` we want to wrap in nim; example: `<math.h>` or `soloud`
* formula: a nim module containing instructions needed to wrap a library; example: https://github.com/nimterop/wrappers/blob/master/src/wrappers/math.nim
  it's typically lightweight (eg < 20 lines for lots of formulas), and, if/when https://github.com/nimterop/nimterop/issues/68 is implemented, can be as simple as:

```nim
import nimterop/cimport
importForeign(headers = "<math.h>", importStdPath = true, ...)
```
or take advantage of platform specific package managers:
```nim
import nimterop/cimport
# on OSX, will, if needed, call `brew install mongo-c-driver` in a customizable brew repo (user's default or a dedicated one)
# we can customize whether to let the user install the library himself or use a best-effort strategy
when defined(osx):
  importForeign(headers = "mongo.h", brewName = "mongo-c-driver", linkFlags = "-lmongoc")
elif defined(linux):
  importForeign(headers = "mongo.h", aptName = "mongo-c", linkFlags = "-lmongoc")
```

or use full customization written in pure nim, including running arbitrary shell commands, eg:
```nim
import nimterop/cimport
importForeign(url = "https://github.com/mongodb/mongo-c-driver", ...)
# platform specific install steps goes here; eg `execShellCommand("cmake ...")`
```

* `nimwrap`: a binary to manage formulas, analog to `brew` in homebrew-linguo, eg:
  `nimwrap list`, `nimwrap search`, `nimwrap create`
  Note: details on scope of `nimwrap` are still TBD; it's not intended as replacing `nimble`, but is complementary, dedicated for managing wrappers, helping create wrappers, detect when a new release of an upstream library `foo` is released, suggest a way to update formula etc (analog to `brew bump-formula-pr`), get info for a formula (including details about upstream library), etc. A lot of `brew` features are relevant here.
* `toast`: binary that translates foreign code to nim source code (eg: .h, .c, more can be added later)
* `nimterop`: repo that handles all the logic/ building blocks / helpers to create a formula
  * it's hosted at https://github.com/nimterop/nimterop
  * it's analogous to https://github.com/Homebrew/brew
  * it also provides other helpers to help write a formula using reusable components, eg `gitClone`
  * it includes `toast`; it uses `tree-sitter` currently, later maybe can also use `libclang` or use `clang` binary for more advanced C++ interop, if needed
  * it doesn't maintain any formulas/wrapped library except for a few intended for testing, but these are not intended to be used from outside
* `wrappers`: repo that maintains a (growing) list of formulas
  * it is analog to https://github.com/Homebrew/homebrew-core/tree/master/Formula
  * it's hosted at https://github.com/nimterop/wrappers
  * it depends on `nimterop`

## Usage for client nim code

client nim code (eg in a different nimble package `bar`) can use a formula as follows: 
* in bar.nimble add `requires wrappers`
* then any module inside `bar` pkg can just `import wrappers/foo` to import the thin wrapper for foreign library `foo`
* this will automatically create a thin wrapper, including in some cases calling `git clone` for that foreign library sources, build foreign library etc.
* this will be cached so heavy work (eg foreign library install, if needed) will be done only once or once per trigger (eg when `wrappers/foo` is updated)

Note: adding `requires wrappers` in a nimble pkg will only cause `wrappers` repo to be cloned, but by itself none of the formulas will be expanded into wrappers (so it' won't pull in the dependencies for `foo` until a client code is compiled with a `import wrappers/foo` statement); each formula is independently expanded/installed into wrappers: it is a pay-for-what-you-use model.

## versioning (TBD)

TODO: this section needs more details and precision

* this is modeled in approximately the same way as homebrew:
* a foreign library (eg llvm) can have multiple versions that can co-exist, eg:
```
brew -S llvm
==> Formulae
llvm ✔                                    llvm@3.9 ✔                                llvm@4 ✔     
```

As in most things, adding 1 level of indirection makes this possible; this is how this could work:
* a single file `wrappers/formulas/soloud.nim` contains wrapper generators that support multi-version upstream libraries
* user code doesn't import directly `import wrappers/formulas/soloud`; instead they import:
```
import wrappers/soloud # points to generated code: wrappersRoot/build/wrappers/soloud (tracks upstream HEAD version of soloud)
import wrappers/soloud_v2 # points to generated code: wrappersRoot/build/wrappers/soloud_v2 (tracks upstream version 2.X of soloud)
```
* note: `wrappersRoot/build/` is gitignore'd; only the formula is version controlled

