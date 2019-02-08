## timothee
* ~~fix relativePathNaive => https://github.com/nimterop/nimterop/pull/115~~
* address this: https://github.com/nimterop/nimterop/pull/116/files#r255248721
> How about putting this in compat and importing? Not sure if nimble can import but worth checking.

* ~~add theindex.html to readme~~ fixed in PR

## genotrance:
* is this still relevant?
  Interestingly, the tree-sitter functionality is [wrapped](https://github.com/genotrance/nimtreesitter) using c2nim and nimgen at this time
* move https://github.com/genotrance/nimtreesitter to https://github.com/nimterop/nimtreesitter + update README link

### Depending on when Nim fixes upstream
* Remove hack around duplicate files in cCompile
* Fix exclude to seq[] in cCompile