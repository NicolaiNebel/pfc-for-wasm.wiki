### Notes/questions about wasm syntax/structure/semantics

## Function table
The wasm runtime keeps a flat, shared table of functions that all modules can
access. The obvious concern here is of course that manually populating the table
in a module should be a bad idea in a lot of cases. Instead, a linking strategy
is required. **Is this correct**

# Keywords/instructions
- *table*: used to define the type of table. **Does it make sense to have other
  types of table?**
- *elem*: used to populate the table at instantiation time. Takes an offset as
  well as a list of function identifiers.
- *call_indirect*: Instruction that takes as its first argument an index into
  the function table. Right now I'm just using the stack machine notation to
  even use this stupid thing. **How to use this with the lispy notation?**

## Memory

Memory is, afaict, also both unstructured and shared between modules. One of the
implications is then that functions can pass pointers to each other to operate
in memory.

- *memory*: defines how much memory the module expects in 64kb pages.
- *store/load*: A family of instructions that take offsets into memory and
  either store or load a value to/from there.

## Tool-chain

- wat2wasm
- wasm-interp
