## CT-Wasm: Type-Driven Secure Cryptography for the Web Ecosystem

[Publication link](http://delivery.acm.org/10.1145/3300000/3290390/popl19main-p73-p.pdf?ip=130.225.188.33&id=3290390&acc=OA&key=36332CD97FA87885%2E8602A718F36E53E1%2E3F3C9694FAFE127B%2E6D218144511F3437&__acm__=1550746080_5305e73aa76701a2498dfcec03366ff5)

# What are the key points?

"We present Constant-Time WebAssembly (CT-Wasm), a type-driven, strict
**extension** to WebAssembly which facilitates the **verifiably** secure
implementation of cryptographic algorithms. CT-Wasm’s type system ensures that
code written in CT-Wasm is both information flow secure and resistant to timing
side channel attacks; **like base Wasm**, these guarantees are **verifiable in linear
time**."

- Provide crypto with same convenience as JS crypto but with *better security
  characteristics*
- Introduce "cryptoraphically meaningful types"
- Mechanized formal model of the type system, proofs, yada yada
- Type system extended with *secret* types. s32 for instance is a *secret* i32.
- That is, the safety property of the programs are ensured by the *type*
  system. I believe that's why the information is lost upon translating from
  CT-wasm to wasm.
- They prove some properties of the type system wrt security and observable
  differences in state.

- Definition of constant time: Do not branch on secrets and do not use secrets
  to perform memory access. So this definition is not directly related to
  complexity analysis. This definition is from [Barthe et al (2014)](https://hal.inria.fr/hal-01101950/document).
- Furthermore it seems like they ensure that secrets can't be used in *leaky*
  operations. *Leaky* means operations that may take a variable amount of
  cycles to perform.

- Central theorem: "all typed untrusted configurations are constant-time."
