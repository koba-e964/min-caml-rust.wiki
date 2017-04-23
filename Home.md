# MinCaml on Rust
This project is a port of [min-caml](https://github.com/esumii/min-caml) from OCaml to Rust.

Currently, nothing works.

## Progress

### Target-independent
| File | Status |
| --- | --- |
| syntax.ml | :white_check_mark: |
| type.ml | :white_check_mark: |
| id.ml | :white_check_mark: |
| lexer.mll | partial (replaced with `nom`) |
| parser.mly | partial (replaced with `nom`) |
| typing.ml | :white_check_mark: (full of ugly hacks) |
| kNormal.ml | :white_check_mark: |
|alpha.ml | 
|anchor.ml
|assoc.ml
|beta.ml
|closure.ml
|constFold.ml
|elim.ml
|inline.ml
|main.ml

### Target-specific
| File | Status |
| --- | --- |
|asm.ml
| emit.ml
| regAlloc.ml
| simm.ml
| virtual.ml

### Known problems
lexer/parser fails to parse identifiers that contain `_` (underscores).