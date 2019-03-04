# Logical Frameworks

## Useful links

- [Wiki page](https://en.wikipedia.org/wiki/Logical_framework)
- [Local copy of ASH thesis](file:///home/nicolai/Downloads/Thesis-CMCCA.pdf)
- [Stack exchange question about higher-order (logic|type theory)](https://math.stackexchange.com/questions/409477/is-higher-order-type-theory-the-same-as-higher-order-logic)
- [Section on First-order dependent type theory](https://en.wikipedia.org/wiki/Dependent_type)

## What it is

From the wikipedia page:

> a logical framework provides a means to define (or present) a logic as a
> signature in a higher-order type theory in such a way that provability of a
> formula in the original logic reduces to a type inhabitation problem in the
> framework type theory.

What does all this mean? What we want a LF to be capable of is *expressing* type
systems by a *signature*. So, apparently, we need a **higher-order type
theory**. It seems to be that a higher-order type theory is indeed a
higher-order logic of some sort. Basically, a logic that lets us quantify over
sorts. This is my understanding of the first type of 'higher-order' described by
the stack exchange answer.

What is meanth by "provability ... reduces to a type inhabitation problem" means
that a formula corresponds to a *type* in the framework theory. That a type is
*inhabited* means that it is not empty. A *construction* of a value of the
correct type means that it *is inhabited* and this is then equivalent to a
*proof* of the formula in the original logic.

**Twelf** implements the LF logical framework.

> To describe a logical framework, one must provide the following:
> 
> 1. A characterization of the class of object-logics to be represented;
> 2. An appropriate meta-language;
> 3. A characterization of the mechanism by which object-logics are represented.

## ASH Thesis notes

These notes will necessarily be messy at first, given my flimsy understanding
of the subject matter.

### Twelf

- LF: A logical framework, a higher-order type theory, which is a lambda
  calculus with dependent types
- Elf: A logic programming language
- Metalogic: Okay this is a bit confusing to me
  - $\forall A \exists B$ is somehow a "meta-theorem" and can be viewed as transformations of terms of A into terms of Ba
  - Twelf has a totality checker to make sure proofs of such a theorem is valid
  - Not sure what this does

### Machine Formalization

The machine formally defined earlier in the thesis is formally defined in Twelf
types and various lemmas are proven for these types.

A step function is defined for the formal step relation of evaluating a program
in the machine.

Section 5.2.4 formalizes a safety property defined in section 2.3.5. This
property relies on *readable* and *writeable* judgements that defines whether a
given address lies in a readable or writeable segment. That is, the safety
property is *memory safety*: That the program will not try to write a read-only
address or read a write-only one.

The safety relation is a function, given a certificate, a loadable program, a
step from one state to the next and a proof that the next state is good, it
gives out a type. Why *type*???

## Relation to the project

Would it be reasonable to encode the formal definition of WASM short-step
evaluation into, say, Twelf and then use LF to encode the types and proofs in
our system and rely on the already existing framework to do some lifting for us?

How would this affect the formalization of our cases?

Also, what on earth about type soundness? We have type soundness for Wasm, we
have it for ct-wasm, but we will not have it when the proofs we bundle with the
binary introduce types. So it seems to me like we need some other scheme.
