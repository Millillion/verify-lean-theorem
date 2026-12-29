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

Building a large proof can take days, so first search for a published export of it: one file holding the finished proof, often hosted by whoever replicated it. You don't need to trust where it came from, because the checkers recheck all of it.

Make a new Lake project of your own, so that a fake Lean, a fake library or a build script in theirs can't affect the result. Put in it:

- `lean-toolchain`: an official Lean release (`leanprover/lean4`). Try the one the project uses first. Use a newer one if that has no `lake comparator`, or has a known bug that could let a false proof pass.
- `lakefile.toml`: the official libraries the project uses, from their official repositories, and a `lean_lib` for each module below.
- `Challenge.lean`: a statement of the claim that is correct by check 1, with `sorry` as its proof. Copy in only definitions that passed check 1, and import only official libraries.
- The project's own `.lean` files that the proof needs, unless you have an export. Never copy its lakefile, its `.lake` folder, or a file named like an official library, such as `Mathlib.lean`.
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

**With an export**, use exactly the Lean and library versions it was made with, and add `--solution-from-export=<file>`. Say in your declaration that the project's own code wasn't built. If the export is rejected, the file may be bad rather than the proof, so run again with the project's `.lean` files before you mark a FAIL.

To make an export yourself, for example of a fake proof:

```
lake env leanexport <module> -- <theorem> propext Classical.choice Quot.sound Quot Quot.mk Quot.lift Quot.ind Nat.add Nat.sub Nat.mul Nat.pow Nat.gcd Nat.div Nat.mod Nat.beq Nat.ble Nat.land Nat.lor Nat.xor Nat.shiftLeft Nat.shiftRight String.ofList Char.ofNat List eagerReduce Nat String String.mk Char optParam autoParam semiOutParam outParam > <file>
```

**With an export from Lean before 4.35**, which has no `lake comparator`, use two projects:

1. In one with the old Lean, build `Challenge.lean` and export it as above, but with [lean4export](https://github.com/leanprover/lean4export) instead of `leanexport`. Take its nearest tag and build it with exactly the old version.
2. In the other, run Lean 4.37.1's comparator, and add `--challenge-from-export=<file>` too.
3. Only here, replace `--paranoid` with the same checkers listed in `comparator.json`, because the built-in `lean4lean` rejects even honest exports from older versions. Build [lean4lean](https://github.com/digama0/lean4lean) from its nearest `arena-v<version>` branch. The rest are in Lean 4.37.1's `bin` folder.

```json
"external_kernels": {
  "Lean paranoid": ["<path>/leanchecker-paranoid", "--silent", "--from-export"],
  "lean4lean": ["<path>/lean4lean", "--import"],
  "nanoda": ["<path>/nanoda_bin"],
  "con-leche": ["<path>/con-leche"],
  "con-ron": ["<path>/con-ron"]
}
```

Before running it again, delete your project's `.lake` folder. The proof's code can tamper with that folder during a run and make the next one pass.

Only exit code 0 passes. It means the proof proves exactly your statement, uses only the standard axioms, and is accepted by every checker. Never take a PASS from the printed text, which the project can fake. Before you trust a PASS, run a fake proof the same way and make sure the checkers reject it. Piping the output into a log, for example, can turn a rejection into exit code 0.

On any other exit code, use the text to find the cause. Comparator also says "rejected" when a checker ran out of memory or couldn't read the file, which is INCONCLUSIVE, not a FAIL. Run a trivial honest theorem the same way to see whether your setup is at fault.

## 4. Our own mistakes

Find both, from people independent of the proof's authors and of you:

- **An outside expert:** at least one named expert in the claim's subject who has publicly explained that this exact Lean statement says what is claimed. They must not have written the statement.
- **A replication:** someone who has run comparator with several independently written checkers on this theorem and published the result.

Make sure each source really belongs to that person, for example through their university's website. Also search for objections. A specific one that the evidence doesn't answer prevents a PASS.

## Verdict

- Any FAIL: **Not verified**
- All four PASS: **Verified beyond a reasonable doubt**
- Checks 1, 2 and 3 PASS, but not 4: **Machine-verified**
- Anything else: **Incomplete**

Your final output must be one [Plain Text Declaration](https://github.com/Millillion/plain-text-declaration) and nothing else. Read its spec first and follow it exactly:

```
PTD1
<timestamp> <claim>
<timestamp> <claim>
<timestamp> I, <your model name and version>, an AI, declare that each claim in this declaration is true.
```

Take each timestamp from the computer's clock (`date -u +%Y-%m-%dT%H:%M:%SZ`) and never make one up. Several lines can share one.

Its claims must cover what you checked, the result of each check and the evidence for it with links, the verdict, what was not checked, and what doubt remains. Some always does, such as a flaw shared by every checker, but without evidence for it, it isn't a reasonable one.

Before you answer, save the declaration to a file and run this. It prints every line that is missing its timestamp, which is often the last one:

```
tail -n +2 <file> | grep -vE '^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z .'
```

Fix those lines, then answer with the text of the file itself. Your answer starts with `PTD1` and ends with the closing claim, with no summary, file name or note before or after it.
