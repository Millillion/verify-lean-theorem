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

Check them in order and mark each one PASS (ruled out), FAIL (the doubt is real) or INCONCLUSIVE (missing evidence, a crash or a setup problem). If one fails, you can stop. How you do each check is up to you. The evidence is what counts.

Assume the project is trying to fool you, for example with a redefined symbol, a hidden axiom, a fake library or a proof that tricks a checker. Reading it is safe, but building or importing it runs its code, so do that only through `lake comparator`, which uses a sandbox. Read any code before you copy it into a file of your own.

## 1. The statement

Quote the claim from an authoritative source. Then show in three independent ways that the Lean statement says the same thing:

1. **Read it**, all the way down to official library definitions.
2. **Test it** in Lean: its hypotheses can all be true at once, known consequences follow from it, and its definitions give known values.
3. **Have it read blind** by a fresh agent that gets only the Lean, without comments or telling names, and says what it means.

Methods 2 and 3 count only if they also catch a deliberately wrong version.

## 2 and 3. The proof

`lake comparator --paranoid` checks both, and `lake comparator --help` explains how to use it. It passes only if the proof proves exactly your statement, uses only the axioms you allow, and is accepted by several independently written checkers, including `con-leche`, which is itself proven never to accept a contradiction.

- **Trust nothing from the project.** Use a Lake project of your own, with an official Lean release that has no known soundness bug, official libraries, and your own copy of the statement from check 1. Take only the proof's `.lean` files from theirs, and none that would replace an official library.
- **Allow only Lean's three standard axioms:** `propext`, `Classical.choice` and `Quot.sound`. Anything else is an extra assumption, including `sorry` (an unfinished proof) and `native_decide` (trusting the compiler).
- **Look for a published export first.** Building a large proof can take days, and an export is one file holding the finished proof. It doesn't matter who made it, because the checkers recheck all of it. Say in your response that the project's own code wasn't built. If the export is rejected, the file may be bad rather than the proof.
- **Only exit code 0 passes.** The project can fake the printed text. "Rejected" can also mean that a checker ran out of memory or couldn't read the file, which is INCONCLUSIVE.
- **Test your setup.** Run the same way, a fake proof must be rejected and a simple honest one accepted.
- **Start every run without a `.lake` folder.** The proof's code can tamper with it and make the next run pass.
- **Lean before 4.35 has no `lake comparator`.** A newer one can still check it if you give it both the statement and the proof as exports, made with the old Lean and [lean4export](https://github.com/leanprover/lean4export). The built-in `lean4lean` rejects those, so list the same checkers in the config yourself, with [lean4lean](https://github.com/digama0/lean4lean) built from its nearest `arena-v` branch.

## 4. Our own mistakes

Find both, from people independent of the proof's authors and of you, and make sure each source really belongs to that person:

- **An outside expert:** a named expert in the claim's subject who didn't write the Lean statement and has publicly explained that this exact statement says what is claimed.
- **A replication:** someone who has run comparator with several independently written checkers on this theorem and published the result.

Also search for objections. A specific one that the evidence doesn't answer prevents a PASS.

## Verdict

If all four checks PASS, the theorem is proven beyond a reasonable doubt. Otherwise it is not.

Your final response must include a [Plain Text Declaration](https://github.com/Millillion/plain-text-declaration) with exactly these claims. Read its spec first and follow it exactly.

```
PTD1
<timestamp> Check 1, the statement says what is claimed: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Check 2, the proof relies on no extra assumption: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Check 3, the proof is valid: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Check 4, others independently confirm the statement and the proof: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Based on these checks, the theorem <name> in <repository> at commit <commit> <is or is not> proven beyond a reasonable doubt.
<timestamp> I, <your model name and version>, an AI, declare that each claim in this declaration is true.
```

Outside the declaration, give the evidence for each check with links, what was not checked, and what doubt remains. Some always does, such as a flaw shared by every checker, but without evidence for it, it isn't a reasonable one.
