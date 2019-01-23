## goal
* solve naming issues like discussed in https://github.com/genotrance/nimterop/wiki/identifier-mapping-proposal in a user defined way
* give user full control over what gets mapped
* be completely optional (nimterop shd work wo it, eg for simple cases)

## use cases
* a user may want to just import a few decls that don't produce a large nim wrapper (pay-for-what-you-use)
* a user may want to exclude some decl's that are un-needed and maybe harmful (eg would cause name clash w other libs)

## proposal
allow passing to nimterop a callback that allows custom renaming, custom mapping etc

```nim
import nimterop/cimport
proc nameMap(srcName: string): string =
  if srcName.startsWith "_": result = "c_" & srcName
  elif srcName == "fooBar_baz": result = "c0_fooBar_baz"
  elif srcName == "foobar_baz": result = "c1_foobar_baz"
  elif srcName.match(someRegex): result = "" # empty means don't map; we can use arbitrary user defined logic
  else: result = srcName
   
cAddCallback(nameMap=nameMap)
cCompile("clib/src/*.c")
```



## implementation details
in `proc getToast(fullpath: string, recurse: bool = false): string =`, instead of calling toast at CT, at CT we now recompile toast (with plugin proc serialized as string); caching avoids recompiling if it can be avoided; and then run the recompiled toast


```nim
type NimteropOption = object
  filters: seq[string] # contains regexes to filter
  renamers: seq[string] # contains regexes to rename
```


