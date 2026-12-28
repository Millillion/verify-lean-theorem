---
name: verify-lean-theorem
description: An AI agent skill that verifies beyond a reasonable doubt that a Lean theorem both says what is claimed and is proven. Use when asked to check, verify, audit or trust a Lean theorem or proof, or any claim that something was proven in Lean.
---

# Verify a Lean theorem

Nothing is ever proven with absolute certainty, so the standard here is beyond a reasonable doubt: evidence has ruled out every reasonable way the claim could be wrong. There are four, and any of the first three can be an honest mistake or deliberate cheating:

| | Reasonable doubt | Ruled out by |
|---|---|---|
| 1 | The statement doesn't say what is claimed | Three independent methods, with the work shown |
| 2 | The proof relies on an extra assumption | Allowing only Lean's three standard axioms |
| 3 | The proof is invalid | Several independently written checkers, including one that is itself proven sound |
| 4 | We made a mistake | An outside expert confirms the statement, and someone else gets the same result on the proof |

Check them in order and mark each one PASS (ruled out), FAIL (the doubt is real) or INCONCLUSIVE (missing evidence, a crash or a setup problem). If one fails, you can stop.

Assume the project is trying to fool you, for example with a redefined symbol, a hidden axiom, a fake library or a proof that tricks a checker. Reading it is safe, but building or importing it runs its code, so do that only through `lake comparator`, which uses a sandbox. To experiment with a definition, read it first, then copy it into a file of your own.

## 1. The statement

Quote the claim from an authoritative source. Then check that the Lean statement says the same thing in three ways, and show the work:

1. **Read it.** Unfold every hypothesis, definition, instance and notation down to official library definitions, and compare the result with the source, clause by clause.
2. **Test it.** In Lean, show that its hypotheses can all be true at once, that known consequences follow from it, and that its definitions give known values on real examples.
3. **Have it read blind.** Give a fresh agent only the Lean, with comments removed and telling names changed. Ask what it says in plain mathematics, and compare the answer with the source.

Try methods 2 and 3 on a deliberately wrong version too. A method that doesn't catch the error doesn't count.

## 2 and 3. The proof

One command checks both. It needs Linux with elan and bubblewrap.

Make a new Lake project of your own, so that a fake Lean, a fake library or a build script in theirs can't affect the result. Put in it:

- `lean-toolchain`: an official Lean release (`leanprover/lean4`). Try the one the project uses first. Use a newer one if that has no `lake comparator`, or has a known bug that could let a false proof pass.
- `lakefile.toml`: the official libraries the project uses, from their official repositories, and a `lean_lib` for each module below.
- `Challenge.lean`: a statement of the claim that is correct by check 1, with `sorry` as its proof. Copy in only definitions that passed check 1, and import only official libraries.
- The project's own `.lean` files that the proof needs. Never copy its lakefile, its `.lake` folder, or a file named like an official library, such as `Mathlib.lean`.
- `comparator.json`:

```json
{
  "challenge_module": "Challenge",
  "solution_module": "<module with the proof>",
  "theorem_names": ["<theorem>"],
  "permitted_axioms": ["propext", "Classical.choice", "Quot.sound"]
}
```

Every proof rests on axioms. These three are the ones Lean's mathematics library is built on. Anything else is an extra assumption, including `sorry` (an unfinished proof) and `native_decide` (trusting the compiler).

Run `lake update`, then `lake comparator --paranoid`. Never leave out `--paranoid`: without it, only Lean's own checker runs. With it, several independently written checkers must all accept the proof, including `con-leche`, which is itself proven never to accept a contradiction.

Before running it again, delete your project's `.lake` folder. The proof's code can tamper with that folder during a run and make the next one pass.

Only exit code 0 passes. It means the proof proves exactly your statement, uses only the standard axioms, and is accepted by every checker. Never take a PASS from the printed text, which the project can fake. Before you trust a PASS, run a fake proof the same way and make sure it fails. Piping the output into a log, for example, can turn a rejection into exit code 0.

On any other exit code, use the text to find the cause, and run a trivial honest theorem the same way to see whether your setup is at fault.

## 4. Our own mistakes

Find both, from people independent of the proof's authors and of you:

- **An outside expert:** at least one named expert in the claim's subject who has publicly explained that this exact Lean statement says what is claimed. They must not have written the statement.
- **A replication:** someone who has run comparator with several independently written checkers on this theorem and published the result.

Make sure each source really belongs to that person, for example through their university's website. Also search for objections. A specific one that the evidence doesn't answer prevents a PASS.

## Verdict

- Any FAIL: **Not verified**
- All four PASS: **Verified beyond a reasonable doubt**
- Only 1 to 3 PASS: **Machine-verified**
- Anything else: **Incomplete**

Report the verdict, the evidence for each check with links, what was not checked, and what doubt remains. Some always does, such as a flaw shared by every checker, but without evidence for it, it isn't a reasonable one.
