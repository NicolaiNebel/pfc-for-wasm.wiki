# Wasm static linking convention as a template for proof bundling

[Linking convention](https://github.com/WebAssembly/tool-conventions/blob/master/Linking.md)

A "relocatable" wasm module has an extra data section that defines
transformations needed to relocate the module. These transformations are
basically re-numberings of functions, global variables, events and data
locations. Or, in the words of the authors:
- Merging of function sections (re-numbering functions)
- Merging of globals sections (re-numbering globals)
- Merging of event sections (re-numbering events)
- Merging of data segments (re-positioning data)
- Resolving undefined external references

The linking section contains a number of relocation entries. Each entry defines
the type of symbol to relocate, its position in the code and its index in the
symbol table. This information can then easily be used by a linker to re-number
references in the code.

## Is this useful for us?
Probably. I guess its important that a hypothetical
proof section can be extracted from the binary easily and quickly.

It's afaict important that the proof section specifies three things:
- The properties being proven, such as what data is considered secret and which
  functions are considered trusted wrt. CT-wasm
- The proof of the promised properties
- Some sort of cryptographic signature such that the proof cannot be tampered
  with

For *CT-wasm* this would mean that the contract
somehow defines the secret values it is protecting. Users should be able to
easily inspect these.

Proofs for, say, safety of *call_indirect* are more like static proofs of
optimisation properties. Depending on the speed of verification, the proof
could be checked by either just an optimising compiler or both it and the
streaming one.
