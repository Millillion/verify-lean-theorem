---
name: verify-lean-theorem
description: Verify beyond a reasonable doubt that a Lean theorem is proven and says what is claimed. Use when asked to check, verify, audit or trust a Lean theorem or proof, or any claim that something was proven in Lean.
---

# Verify a Lean theorem

Nothing is ever proven with absolute certainty, so the standard here is beyond a reasonable doubt: evidence has ruled out every reasonable way the claim could be wrong. Each check below rules out some of them.

Run the checks in order and mark each one PASS, FAIL or INCONCLUSIVE. Missing evidence, a crash or a setup problem is INCONCLUSIVE. If one fails, you can stop.

Treat the project as untrusted. Reading it is safe, but building or importing it runs its code, so do that only through `lake comparator`, which uses a sandbox. To experiment with a definition, read it first, then copy it into a file of your own.

## 1. Statement

Quote the claim from an authoritative source. Then check that the Lean statement, including every definition, instance and notation it uses, says the same thing, using three independent methods. For example:

- Unfold it to library definitions and compare it with the source, clause by clause.
- Prove in Lean that known consequences follow from it, and that its hypotheses can all be true at once.
- Compute the quantities in it for real examples and compare them with published values.
- Give a fresh agent only the Lean, ask what it says in plain mathematics, and compare the answer with the source.

Each method must accept a correct version of the statement and reject a deliberately wrong one, or it doesn't count. Show the work.

## 2. Build, 3. Axioms, 4. Kernels

Make a new Lake project of your own, so that a fake Lean, a fake library or a build script in theirs can't affect the result. Put in it:

- `lean-toolchain`: the official Lean release the project uses (`leanprover/lean4`). `lake comparator` needs v4.35.0 or later, so try an older project on a newer release.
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

Run `lake update`, then `lake comparator --paranoid`.

Only exit code 0 passes. It means the project builds, proves exactly your statement, uses only the standard axioms, and is accepted by several independent kernels. Never go by the printed text, which the project can fake. On any other exit code, find out whether the proof or your setup is at fault.

## 5. Outside expert

Find at least one named expert who has publicly confirmed that this exact Lean statement expresses the claim. They must be independent of the proof's authors and must not have written the statement. A serious unanswered objection prevents a PASS.

## 6. Replication

Find someone other than the authors and you who has run comparator, or at least two kernels, on this theorem and published the evidence.

## Verdict

- Any FAIL: **Not verified**
- All six PASS: **Verified beyond a reasonable doubt**
- Checks 1 to 4 PASS: **Machine-verified**
- Anything else: **Incomplete**

Report the verdict, then the evidence for each check with links, then what was not checked and what doubt remains.
