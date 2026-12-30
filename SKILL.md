---
name: verify-lean-theorem
description: An AI agent skill that verifies beyond a reasonable doubt that a Lean theorem both says what is claimed and is proven. Use when asked to check, verify, audit or trust a Lean theorem or proof, or any claim that something was proven in Lean.
---

# Verify a Lean theorem

Nothing is ever proven with absolute certainty, so the standard here is beyond a reasonable doubt: evidence has ruled out every reasonable way the claim could be wrong. There are four, and any of the first three can be an honest mistake or deliberate cheating:

| | Reasonable doubt | Ruled out by |
|---|---|---|
| 1 | The statement doesn't say what is claimed | Three independent methods, with the work shown |
| 2 | The proof proves something else, or relies on an extra assumption | Comparing the two statements, and allowing only Lean's three standard axioms |
| 3 | The proof is invalid | Several independently written checkers, including one that is itself proven sound |
| 4 | We made a mistake | An outside human expert confirms the statement, and an outside human gets the same result on the proof |

Do every step below. Don't skip any.

Mark each check:

- **PASS**: every step in it passed.
- **FAIL**: a step found a real problem. Finish that check, then stop and mark the remaining checks INCONCLUSIVE.
- **INCONCLUSIVE**: a step couldn't be finished, for example because a checker ran out of memory or no outside human expert was found.

Never build or run the project's code yourself. It could be malicious. Only `lake comparator` may run it, in its sandbox.

## Check 1: the statement says what is claimed

- **1.1** Quote the claim from an authoritative source.
- **1.2** Read the Lean statement and everything it uses, down to the official libraries, including its numbers and symbols, which a project can redefine. It must say the same as the claim.
- **1.3** Test the statement in Lean, in a file of your own. Its hypotheses must be possible, known consequences must follow from it, and its definitions must give known values.
- **1.4** Give a fresh agent only the Lean, without comments or telling names, and ask what it says. It must not see this conversation, your notes or any other hint, so first ask it what else it can see. If it sees a hint, use another agent. The answer must match the claim.
- **1.5** Repeat 1.3 and 1.4 with a deliberately wrong statement. Both must catch it.

## Check 2: the proof proves that statement with no extra assumption

- **2.1** Search the web for a published export of this proof, which is one file holding the finished proof, and download it. Anyone's will do, because the checkers recheck it.
- **2.2** If there is no export, copy the project's `.lean` files instead, but none that replace an official library.
- **2.3** Make a new Lake project with an official Lean release (4.35 or later), the official libraries in the versions the proof uses, and a `Challenge.lean` with the statement from check 1, every definition it needs written out in full, and `sorry` as its proof.
- **2.4** In `comparator.json`, permit only the axioms `propext`, `Classical.choice` and `Quot.sound`.
- **2.5** Only if the export was made with Lean before 4.35: export `Challenge.lean` with that same Lean and [lean4export](https://github.com/leanprover/lean4export), and pass it with `--challenge-from-export=<file>`. In 2.6, replace `--paranoid` with the same checkers listed under `external_kernels`, using [lean4lean](https://github.com/digama0/lean4lean) built from its nearest `arena-v` branch.
- **2.6** Run `lake comparator --paranoid`, adding `--solution-from-export=<file>` if you have an export. It must find that the proof proves exactly your statement and uses no other axiom. If the statements don't match, find out why. If the proof proves something other than the claim, that is a FAIL. If your own setup is the cause, fix it and run it again, but Lean must prove, without using the proof you are checking, that any new wording in `Challenge.lean` is equivalent to the statement from check 1. Comparator does both before any checker runs, so check 2 can pass even if check 3 can't finish. If a checker rejects the proof, that counts in check 3, not here. `lake comparator --help` explains the setup.

## Check 3: the proof is valid

- **3.1** In that same run, every checker must accept the proof, and the exit code must be 0. Don't trust the printed text alone, because the project can fake it.
- **3.2** If a downloaded export was rejected, run again with the project's `.lean` files. The export may be the problem.
- **3.3** Run a fake proof the same way, in a new folder. Add it with `debug.skipKernelTC`, not `sorry` or an axiom, so that only the checkers can catch it. They must reject it. If a checker accepts it, treat that checker as unfinished: its answer on the real proof doesn't count.
- **3.4** Run a simple honest proof the same way, in a new folder. It must be accepted.

## Check 4: independent humans confirm the statement and the proof

- **4.1** Find a named human expert in the subject who has publicly explained that this Lean statement, or an equivalent one, says what is claimed. They must not have written the statement or the proof. If it is an equivalent one, prove in Lean that the two are equivalent, without using the proof you are checking.
- **4.2** Find a named human who ran comparator with several checkers on this theorem and published that the checkers accepted the proof. The human may have used AI to run it. They must not have written the proof, but they can be the expert from 4.1.
- **4.3** Confirm that each source really belongs to that person.
- **4.4** Search for objections. The evidence must answer every specific one.

## Verdict

The verdict is the first of these that fits:

- All four checks PASS: the theorem **is proven beyond a reasonable doubt**.
- Any check is FAIL: it **is not proven beyond a reasonable doubt**.
- Checks 1 and 2 PASS, and at least one checker accepted the proof: it **is supported by clear and convincing evidence, but is not yet proven beyond a reasonable doubt**.
- Anything else: it **is not yet proven beyond a reasonable doubt**.

## Output

Write two files, named after the theorem, such as `weak-bsd.ptd` and `weak-bsd.md`.

**The `.ptd` file** holds the result: one [Plain Text Declaration](https://github.com/Millillion/plain-text-declaration) with exactly these claims, and nothing else. Read its spec first and follow it exactly.

```
PTD1
<timestamp> Check 1, the statement says what is claimed: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Check 2, the proof proves that statement with no extra assumption: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Check 3, the proof is valid: <PASS, FAIL or INCONCLUSIVE>, accepted by <number> of <total> checkers
<timestamp> Check 4, independent humans confirm the statement and the proof: <PASS, FAIL or INCONCLUSIVE>
<timestamp> Based on these checks, the theorem <name> in <repository> at commit <commit> <verdict, in the exact words in bold above>.
<timestamp> I, <your model name and version>, an AI, declare that each claim in this declaration is true.
```

If there is no repository, replace `in <repository> at commit <commit>` with one of these, where the hash is of the Lean file you checked:

- If the file is on the web: `in the file at <URL> with SHA-256 <hash>`
- Otherwise: `in the file with SHA-256 <hash>`

If you checked the proof with a patch, add `, with the patch <URL> (sha256 <hash>) applied,` after the commit.

**The `.md` file** is the report. Make it irreducibly simple: plain words, short sentences, and only what a reader needs to judge the verdict. When you have a draft, go through it line by line and delete everything that could go without weakening the evidence. Never cut a fact that counts against the verdict. Padding wastes the reader's time and hides what matters.

Use any form you like, but it must include:

- the claim in plain words
- the verdict, in the same words as the `.ptd` file
- the theorem's name, where to find it, and its versions of Lean and Mathlib
- the Lean statement, or a link to it if it's too long to quote
- the evidence for every step by its number, in a line or two where possible, with links, and the reason if a step wasn't needed or couldn't be finished
- what doubt remains
- that an AI wrote it, and which one

The report must make sense by itself, so don't point to files its readers can't open.

If you checked more than one version of a proof, write one `.ptd` file for each, such as `strong-bsd-patched.ptd`, and cover them all in one report.
