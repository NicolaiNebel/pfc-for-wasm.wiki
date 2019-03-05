# PCC

## [Original PCC Paper](http://www.cs.jhu.edu/~fabian/courses/CS600.624/proof-carrying-code.pdf)

- They use extensions of *first-order predicate logic*. "The extensions are
  predicates denoting application-specific safety requirements, together with
  their derivation rules.".
- The interface is a set of pre- and postcondition predicates for the imported
  functions.
- What is a "Floyd style verification condition generator"?
  - Given the program, pre- and postconditions, it produces a verification
    condition predicate. If this predicate can be proved in the logic, then the
    program satisfies the correct invariants. The safety proof is then an
    encoding of a proof of just this predicate.
- The safety policy requires that foreign code maintains the data-representation
  invariants in the run-time. That is, it only reads from valid addresses

- Floyd style verification can be read about in [4]
- Both producer and comsumer conpute the verfication condition (VC)
- Loop invariants must be given. Makes sense. Wasm has annotations on blocks,
  which is a form of invariant.

- The pre- and post-conditions are, in this case, that the input and return
  types are as expected. The *typing rules* for the safety proof ensure that the
  program only *reads* valid memory addresses. The safety proof does not state
  anything about writing memory, but maybe the chosen assembly language has
  something special going on there.

- The logic used to encode safety proofs is represented using LF

- Theorem 3.2 and Corollary 3.3 are interesting, but I can't parse their
  symbols.
