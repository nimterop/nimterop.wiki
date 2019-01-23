https://github.com/genotrance/nimterop/wiki/identifier-mapping-proposal#proposal-5-swig-like-approach-but-better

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

