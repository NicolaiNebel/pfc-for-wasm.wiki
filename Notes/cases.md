# Cases in PCC for Wasm
## CT-wasm
### What do we want to express?

CT-wasm defines a 'secret' type of integers, along with a list of 'trusted'
functions. A typing of CT-wasm ensures that only trusted functions can divulge
secret information, any other functions cannot declassify secrets. In addition,
secret types have very limited operations defined on them, so some side-channel
attacks are (theoretically) eliminated.

### How could we conceivably express it?

Our checkable proof should define the following notions:

- The 'secret' integer type, along with its typing rules, probably as a
  straight extension of WASM types.
- The locations of all introductions of 'secret' integers
- The identifiers of 'trusted' functions
- A typing of the WASM program, with secret types at all the locations defined
  here.

## Safe call_indirect
### What do we want to express?

**call_indirect** is (I believe) the most complicated opcode in Wasm to
evaluate. The precise operation is defined in the core spec. It involves doing
several extra checks and, if any of them fail, immediately trap. We want to
prove that some or all of these checks are unnecessary, which would unlock
runtime optimisations.

The checks are:
- That $i$, the function index, within bounds of the table
- That $table[i]$ is initialized
- That the type of $table[i]$ matches the expected type

### How could we conceivably express it?

This case is pretty involved. We want to be able to express types that encode
that one or more of these checks are 'safe', but we may also want to be able to
encode types that 'in the presence of some information, this call will be safe'.
This is for instance usable in definitions of higher-order functions, where in
some evaluations of the function a call may be safe where it in general is not.

- Types that denote *safe* indirect calls as opposed to normal ones
- Locations of calls that can be determined safe, or conditionally safe
- A typing that shows this safety to be consistent
