# WebAssembly spec: Reread "Bringin the web up to speed..."
## Basics
### Functions and memory.
Basically, functions are not first-class objects. We don't pass around pointers,
we pass around indexes into a function table. Function code, static data and the
call stack is stored separately from memory, so if sandboxing holds, then a wasm
function can only access wasm memory.

Modules define how much memory they need initiallu statically, but there are
opcodes to dynamically grow or shrink this space. It is possible for modules to
access the memory of imported modules, but this needs to be done explicitly by
*import/export* definitions.

### Structured Control Flow

*block*, *loop* and *if* constructs define blocks with labels that point in or
out of them. No labels exist without an accompanying control flow construct,
which means that labels define nested structures. In the binary format, the
labels are actually just defined as their level of nesting, so a *(br 0)* means
jump to the outermost block label.

**What are the implications of this, or what happens if they're not?**:
"This ensures by construction that control flow cannot form irreducible loops,
contain branches to blocks with misaligned stack heights (**This can be
type-checked iirc**), or branch into the middle of a multi-byte instruction.
These properties allow WebAssembly code to be validated in a single pass,
compiled in a single pass, or even transformed to an SSA-form intermediate form
in a single pass." (**What is SSA-form?**)

Also: wasm uses stack unwinding when performing breaks
and returns. The relevant opcodes take an optional extra argument if their type
demands a certain stack layout. In the case of return, this means that the
opcode takes one argument that is the function return value.

Control flow constructs (and, in fact, all instructions) have *function types*
that corresponds to the stack layout before and after the instructions run.
Calls can easily be typed statically, since the (minimal) types of functions are
given by their signature. Indirect calls take as an argument a type parameter
that specifies the type. The same goes for *br_if*, iirc.

## Validation

    - Simple type system, to make type checking possible in a single pass.
    - Every sequence of instructions in the program has a function type that
    denotes the state of the stack before and after the instructions. This
    perhaps explains the structured control flow?
    - If we have non-nested control flow constructs, then the type of a label
    may depend on any number of jumps anywhere in the function body. **Does
    this make it impossible to type a program in one pass? Can it make it
    impossible to type some programs at all?**


### From the [spec](https://www.w3.org/TR/wasm-core-1): Execution
The Wasm core spec has english step-by-step descriptions of the actions needed
to evaluate the different wasm opcodes. The [call_indirect
section](https://www.w3.org/TR/wasm-core-1/#-hrefsyntax-instr-controlmathsfcall_indirectx%E2%91%A0)
is interesting: Several assertions are marked as being true "due to validation",
which means properties that are statically verified. For *call_indirect*, these
are that the ftable, the expected function type and the function index on the
stack exists. This leaves some dynamic checks: that the index does not exceed
table size, that the index actually points to a defined function and that the
function pointed to has the correct type. It would be interesting to be able to
sometimes prove these last attributes to be true as well. In order of perceived
difficulty:
- That the function index is smaller than table size
- That the function index points to a defined function
- That the function index points to a funciton of the correct type

Skimming the spec reveals a few more dynamic checks:
- Unary and binary operators trap if they happen to be undefined for
  their arguments. Maybe supply proofs for invocations that the arguments
  always are such that the operation is defined.
- Memory operations dynamically check that memory access is in bounds. We
  might supply a proof that (for instance static) memory access is in
  bounds always.

# Extra stuff

It could be interesting to arrive at a framework that can support proofs for
sequences of instructions, but lets focus on single instructions and program-wide
properties. If better granularity is a natural extension, then great. Otherwise,
accept the loss.

By the way, modifying the execution of opcodes is a pretty deep extension to
wasm.
