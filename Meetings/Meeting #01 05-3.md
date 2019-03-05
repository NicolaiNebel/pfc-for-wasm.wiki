# Meeting #01 05/3

## Agenda
- PCC embedding in wasm binaries

- Typed Assembly Language
  - Stack typing
  - Expressibility, relation to logics

- Cases
  - CT-wasm
  - Safe *call_indirect*

- Logical Frameworks
  - Twelf
  - Encoding of Wasm step relation

- Work for next week
  - More precise fleshing out of cases?
  - More investigation of frameworks?

## Notes

- PCC embedding and linking
  - It's brought up that binaries ready for static linking and even dynamic
    linking are possible cases for PCC. For instance, that a relocatable binary
    preserves its semantics after relocation.

- Logical frameworks
  - Can Twelf be used as prototype? "Well, yes, but...". Twelf is good at
    describing transistion systems, but useful things like numbers are difficult
    to work with.

- Cases
  - I had a fundamental misunderstanding of what a case involves. It is the
    code *consumer* that provides the interface. In essence, "If your module
    supports this safety policy, then I will interact with it in this way".
  - CT-wasm and call_indirect deal with two different types of properties. In
    the first case our safety policy is an extension of the wasm type system,
    where we're essentialy adding a type. With the second case we're expressing
    certain properties of the arguments of opcodes wrt. the rest of the module.
  - It was brought up that Wasm constructs a typing (a proof) that certain
    properties always hold on the fly. For this, it needs some annotations
    (hints) on signatures and calls.

## Action Items
- Elaborate on the use cases CT-wasm, call_indirect optimization, static linking
  and, optionally, dynamic linking. Define safety properties (the
  interface/typing) and how a proof of such an interface would look.
- Reread the original PCC paper. Identify the precise details of how the safety
  policy and proofs play together. Write around a page of notes.

NOTE: Next meeting is on thursday 14/03, 13:00
