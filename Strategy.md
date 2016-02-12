# wrenjs

## Purpose
Wrenjs should have a JS API nearly identical to the C API. This would help JavaScript developers who want to write their own wren/js bindings.

### Auto-Generating Bindings
A script that parses `wren.h`, detects structs and functions, and outputs `glue.c`, binding the C api to JavaScript. I'll be writing this initially in Dart, since it's a language I know well, and it's close syntactically to wren.

It would be particularly interesting to write this in wren, building a VM with `libuv` and running the script through it. This would require writing a 'tokenizer' library in wren, and the use of a kind of package manager to import it.