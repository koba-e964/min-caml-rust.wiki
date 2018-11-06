# MinCaml on Rust
This project is a port of [min-caml](https://github.com/esumii/min-caml) from OCaml to Rust.

Currently, architecture-independent features work. Architecture-dependent features are not working.

## Progress

### Target-independent
| File | Status |
| --- | --- |
| syntax.ml | :white_check_mark: |
| type.ml | :white_check_mark: |
| id.ml | :white_check_mark: |
| lexer.mll | ✅  (replaced with `nom`) https://github.com/koba-e964/min-caml-rust/wiki/parser-port |
| parser.mly | ✅  (replaced with `nom`) |
| typing.ml | :white_check_mark: (full of ugly hacks) |
| kNormal.ml | :white_check_mark: |
|alpha.ml | ✅  |
|beta.ml | ✅  |
|assoc.ml | ✅  |
|inline.ml | ✅  |
|constFold.ml | ✅  |
|elim.ml | ✅   (threshold = 50, recursive functions like in `ack.ml` blow up)|
|anchor.ml | For html generation, not necessary for our project |
|closure.ml | Partially tested |
|main.ml

### Target-specific (x86)
| File | Status |
| --- | --- |
|asm.ml | ✅ |
| emit.ml
| regAlloc.ml
| simm.ml | ✅ |
| virtual.ml | -> `x86/virtual_asm.rs`, ✅  |

## Known problems

## TODOs
- How to install rust-clippy changed. Need to fix `.travis.yml`.
