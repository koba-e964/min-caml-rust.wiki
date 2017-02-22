# MinCaml on Rust
This project is a port of [min-caml](https://github.com/esumii/min-caml) from OCaml to Rust.

Currently, nothing works.

## Progress

### Target-independent
| File | Status |
| --- | --- |
| syntax.ml | :white_check_mark: |
| type.ml | :white_check_mark: |
| id.ml | partial |
| lexer.mll | partial (replaced with `nom`) |
| parser.mly | partial (replaced with `nom`) |
| typing.ml | partial (`deref_typ`, `deref_term` and `occur` are almost done, `g` and `unify` are not yet finished) |
|alpha.ml | 
|anchor.ml
|assoc.ml
|beta.ml
|closure.ml
|constFold.ml
|elim.ml
|inline.ml
|kNormal.ml
|main.ml

### Target-specific
| File | Status |
| --- | --- |
|asm.ml
| emit.ml
| regAlloc.ml
| simm.ml
| virtual.ml
