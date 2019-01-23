goal: find an automatic name mapping from C(C++ etc) decl to nim decl in a way that works reliably, eg:
* problem1: wrt to edge cases like https://github.com/genotrance/nimterop/issues/42:  C defines `GL_BYTE` and `GLbyte`
* problem2: wrt C/C++ symbol using a reserved nim keyword eg `proc` ; note : current approach for that is to gen w backtick
* problem3: C defines `foobar` and `fooBar`

# links
* https://nim-lang.github.io/Nim/nep1.html
* https://github.com/genotrance/nimterop/issues/42
* https://github.com/nim-lang/Nim/issues/8807
* https://github.com/Syniurge/Calypso/issues/92
* http://www.swig.org/Doc1.3/SWIG.html#SWIG_nn47

best approach IMO (@timotheecour): proposal 4 (requires a compiler patch), but proposal 5 (SWIG-but-better) should be implemented regardless

# proposal 1: depends on compiler change

this would be 100% fixed by https://github.com/nim-lang/Nim/issues/8807, no weird edge cases, it would `just work`, all the time.

Variants of that RFC would work too, eg using any other character in place of `_` to diable style sensitivity would be ok:
## variant 1
```nim
typedef _GL_BYTE = ...
typedef _GLbyte = ...
```

## variant 2
with `ç` (easy to type or copy paste: ALT + C on OSX)
```nim
typedef çGL_BYTE = ...
typedef çGLbyte = ...
```

## variant 3
approach used in Calypso (D's closest cousin to nimterop)
```nim
typedef ℂGL_BYTE = ...
typedef ℂGLbyte = ...
```

## variant 4
approach similar to how nim stdlib does today: make a leading `c_` or `C_` disable style insensitivity:
```nim
proc c_myfun()
proc c_my_fun()
typedef C_GL_BYTE = ...
typedef C_GLbyte = ...
```

## proposal
(note: this works with any variant for what should the leading special symbol be, whether it's `_` or `c_` or `ç`)
* nimgen would produce decls with leading `_` and preserve the exact C decl name
* nim code using that decl can (and in most cases will) omit the `_` (and use it in any style insensitive way, eg: `Glbyte` or `Gl__b_Yte`), but it would give CT ERROR if doing 2 symbol clash
* or in the rare cases where symbols can clash due to stlye unsensitivity, user prefix with `_` and style insensitivity is disabled => `_GL_BYTE`

## example
* day 1: opencv has `foo_bar` ; nimterop translates as `_foo_bar` ; nimterop wrapper user calls it as `fooBar` or `_foo_bar`(exact match if leading `_`)
* day 2: opencv introduces a new `_fooBar`; now it gives a CT error for a nim user calling `fooBar` but not for `_foo_bar` ; the nim user can change this (rare!) CT error with: `_foo_bar` or `_fooBar`

the breakages are SANE, ie CT error instead of silently doing wrong thing


# proposal 2: does not depend on compiler change; use 1 special unicode character

* map `GL_BYTE` to `GL_BYTE` ~~or `gL_BYTE` depending on whether it’s a type or not~~
* if nimterop detects a name clash (RARE CASE!), use your favorite unicode char as replacement for `_` and ZERO other change from C decl, eg: `GLçBYTE` and `GLbyte`
  a higher level manual wrapper lib can give nicer aliases for these rare cases
* still generate `_Kernel`, but using same unicode, eg: `çKernel`

downsides:
* may be annoying to type `ç`
* doesn't handle problem3 (only problem1 and problem2)

# proposal 3: use a hash
hash is computed from C decl
C lib:
```c
void normal_fun();

// rare case
void fooBar_baz();
void foobar_baz();

void _bar();
```

nimterop wrapper:
```nim
proc normal_fun()

# rare case
proc c7af1_fooBar_baz()
proc c42b0_foobar_baz()

void c0az2_bar()
```
mostly fwd compatible (would give sane CT errors)
disadvantages:
* ugly (but shd be rare)

# proposal 4: use backticks everywhere in nimterop; optional use of backticks for callers of nimterop wrappers

C lib:
```c
void normal_fun();

// rare case
void fooBar_baz();
void foobar_baz();

void _bar();
```

nimterop wrapper:
```nim
proc `normal_fun`()

# rare case
proc `fooBar_baz`()
proc `foobar_baz`()

void `_bar`();
```

code calling nimterop wrapper
```nim
normalFun() # or normal_fun or `normal_fun` works too but less recommended according to NEP1

# rare case
fooBar_baz() # CT error: ambiguous symbol detected (unless user calls: import mywrapper except `foobar_baz`)
`fooBar_baz`() # ok
`foobar_baz`() #ok

`_bar`()  #ok
```

note: that one needs a compiler change, ie, allowing style insensitivity when inside quotes;
but probably less controversial than proposal 1 given that quotes can already use illegal (reserved) identifiers eg:
```nim
proc `cast`()
```

## proposal 5: SWIG-like approach, but better

allow passing to nimterop a callback that allows custom renaming:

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

