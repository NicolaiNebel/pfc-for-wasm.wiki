# Meeting #00 26/2

- N forgot to upload an agenda before the meeting.

## Minutes

### Last week

- Read the CT-wasm paper
- Hand wrote some basic wasm functions. The work is in a [scratch file](https://github.com/NicolaiNebel/pfc-for-wasm/blob/master/wasm-playground/mul.wat)
  in the repo.
- Did a bit of reading on a paper on a Proof Transforming Compiler

### Relevant Cases
#### CT-wasm
CT-wasm has quite properties relating to the use of secret data embedded into
the type system. If a CT-wasm program type checks, then it has those properties.
A good case for PCC with wasm is that we might be able to generate a proof for
the wasm program relaxed from CT-wasm by using the CT-wasm typing.

#### Safe call_indirect

The *call_indirect* opcode in wasm requires lots of checks and follows at
runtime. For instance, the table index needs to be verified to be valid and
the function found in the table must have the correct type. If a proof could be
generated that guarantees the call to be valid (or even statically decidable),
it could unlock optimisations in the program code.

### TAL

Typed Assembly Language. It exists. Need to read more.

## Action Items

- Typed Assembly Language: Write half a page of notes on the type system of TAL
  wrt. stack variables, registers, etc and compilation from a FP language to it.
- WebAssembly spec: Reread "Bringin the web up to speed..." with an eye on
  validations and restrictions in control flow. Write a section of notes on both
  subjects.
- Read up on Wasm linking convention. Can it be used as a template for bundling
  proofs with binaries?
- Read Anders Starcke Henriksens thesis. Write half a page of notes, be
  especially mindful of the logic used for proofs.
- Make the use cases more concrete and fleshed out: Design types of proofs that
  it would be great to be able to write in our framework and figure out the
  types of properties they could be described as. Write out half a page of
  thoughts and design on each case.
