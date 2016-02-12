# wrenjs

## Purpose
Wrenjs should have a JS API nearly identical to the C API. This would help JavaScript developers who want to write their own wren/js bindings.

### Auto-Generating Bindings
A script that parses `wren.h`, detects structs and functions, and outputs `glue.c`, binding the C api to JavaScript.

It would be particularly interesting to write this in wren, building a VM with `libuv` and running the script through it. This would require writing a 'tokenizer' library in wren, and the use of a kind of package manager to import it.