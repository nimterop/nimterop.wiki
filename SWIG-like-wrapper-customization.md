## goal
* solve naming issues like discussed in https://github.com/genotrance/nimterop/wiki/identifier-mapping-proposal in a user defined way
* give user full control over what gets mapped
* be completely optional (nimterop shd work wo it, eg for simple cases)

## use cases
* a user may want to just import a few decls that don't produce a large nim wrapper (pay-for-what-you-use)
* a user may want to exclude some decl's that are un-needed and maybe harmful (eg would cause name clash w other libs)

## proposal

### customization via serialized `NimteropOption`

```nim
# in nimteroputils.nim  # imported by `toast` and, if user wants, by user written module that calls `nimterop.cCompiles`
type Behavior = enum kError, kSkip

type Renamer = ref object
  inputRegex: string
  renameRegex: string

type NimteropOption = ref object
  filters: seq[string] # contains regexes to filter
  renamers: seq[Renamer] # contains regexes to rename
  onAmbiguous: Behavior # behavior when nimterop finds ambiguous decl (name clashes after style insensitivity rules)
  onUnrecognized: Behavior # behavior when nimterop finds smthg it can't parse

# in user code
proc getOpt(): NimteropOption =
  result.renamers.add newRenamer(r"^_\w+$", "c0_$1")

cCompile("clib/src/*.c", option = getOpt())
```

Option for serializable data structure:

```nim
  Target = enum
    all
    constants
    enumerations
    procedures
    typedefs

  Matcher = object
    search*: string
    isregex*: bool
    target*: Target

  Replacer = object
    search*: string
    isregex*: bool
    replace*: string
    target*: Target

  Options = object
    prefix*: seq[Replacer]
    suffix*: seq[Replacer]
    filter*: seq[Matcher]
    skip*: seq[Matcher]
    rename*: seq[Replacer]
```

* `NimteropOption` gets serialized and passed to `toast` using either json (but disadvantage of lack of type safety, although we'd still get CT errors if calling `toast` at CT) or using `$`
* `toast` deserializes using either https://nim-lang.org/docs/json.html#overview-unmarshalling (if json) or https://github.com/nim-lang/Nim/pull/10346 (if using `$`)

### predefined default rules
goal: default rules should be good enough to cover the 99% case; user customization shd always be there in case defaults don't work well for a lib


* if symbol starts/ends w `_`, prepend w c_, eg: `bar_foo_` => `c_bar_foo`
* ditto: `_bar_foo` => `c_bar_foo` (same; will very rarely clash causing user override )
* if not, preserve as-is
* in all cases, case/underscores r preservered as is except for leading/ending `_`

### future extension
goal: allow passing to nimterop a nim callback that allows custom renaming, custom mapping etc

implementation:

in `proc getToast(fullpath: string, recurse: bool = false): string =`, instead of calling toast at CT, at CT we now recompile toast (with plugin proc serialized as string); caching avoids recompiling if it can be avoided; and then run the recompiled toast

```nim
import nimterop/cimport
proc nameMap(srcName: string): string =
  if srcName.startsWith "_": result = "c_" & srcName
  elif srcName == "fooBar_baz": result = "c0_fooBar_baz"
  elif srcName == "foobar_baz": result = "c1_foobar_baz"
  elif srcName.match(someRegex): result = "" # empty means don't map; we can use arbitrary user defined logic
  else: result = srcName
   
cCompile("clib/src/*.c", nameMap=nameMap)
```

## solves
* good workaround for https://github.com/genotrance/nimterop/issues/42
* good workaround for https://github.com/genotrance/nimterop/issues/52
* fixes https://github.com/genotrance/nimterop/issues/56
* fixes https://github.com/genotrance/nimterop/issues/9

## optional sugar utilities
list of symbols can be defined either manually by user in the file that calls `nimterop.cCompile` or automatically using either https://github.com/nim-lang/Nim/pull/9560 (from top level symbols in a module, which could be another module) or locally, using a macro eg:
```nim
import macros

macro listFuns(name: untyped, body): untyped =
  var names: seq[string]
  for a in body:
    names.add $a[0]
  result = quote do:
    const `name` = `names`

listFuns(foobar):
  proc fun1(): int
  proc fun2(): int

doAssert foobar == @["fun1", "fun2"]
```
