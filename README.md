# verify-lean-theorem

An AI agent skill that checks whether a Lean theorem has been proven **beyond a reasonable doubt**.

Nothing is ever proven with absolute certainty. Even when Lean accepts a proof, the statement might not say what people think it says, the project might cheat, or Lean itself might have a bug.

So this skill holds a theorem to the standard of a criminal trial. It takes each reasonable way the claim could be wrong and looks for evidence that rules it out:

| Reasonable doubt | Ruled out by |
|---|---|
| The Lean statement doesn't say what is claimed | Three independent methods, with the work shown, and an outside human expert |
| The proof is incomplete or rigged | A clean, sandboxed build |
| It assumes something unproven | Allowing only Lean's three standard axioms |
| Lean's proof checker has a bug | Several independent checkers |
| The verifier made a mistake | Someone else getting the same result |

A theorem is called "verified beyond a reasonable doubt" only when every one of these is ruled out. Some doubt always remains, such as a bug shared by every checker, but without evidence for it, it isn't a reasonable one.

## Install

```
npx skills add Millillion/verify-lean-theorem
```

Then ask your agent to verify a Lean theorem. It needs Linux with [elan](https://github.com/leanprover/elan) and [bubblewrap](https://github.com/containers/bubblewrap).
