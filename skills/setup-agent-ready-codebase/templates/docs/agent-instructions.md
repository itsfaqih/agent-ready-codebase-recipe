# Agent instructions and context audit

Unstructured agent-facing prose spends context load and drifts from the code. Replace every enforceable rule with executable code, types, lints, or tests, and prove empirically through a **blinded ablation** that any remaining text earns its context window.

Scope: every unstructured agent-facing file in the repo — `AGENTS.md`, `CLAUDE.md`, local skills, editor rules (such as `.cursor/rules`), and architecture or spec markdown docs.

## Steps

1. **Inventory.** List every agent-facing doc, rule, and skill file with its byte size, and classify every claim in it into one of three buckets:
   - **Restates code, types, or environment**: already expressed by source files, types, config, script lists, or `--help` → delete.
   - **Mechanically enforceable**: checkable by a linter, compiler check, typed API, or test → convert into a check, then delete the prose.
   - **Irreducible judgment call**: a convention, tradeoff, or gotcha no automated check can catch → candidate to keep, only if concise.

   Done when every agent-facing file in the repo has its byte size recorded and every claim in it is classified into one of the three buckets.

2. **Prune and enforce.** Move every **mechanically enforceable** claim into CI, lints (`docs/lint.md`), compiler checks, typed APIs, or tests first, and verify each new check fails on the violation (the red check in `docs/falsifiable-tests.md`). Delete all dead prose (every restatement and every newly enforced claim), and shrink root `AGENTS.md` to pointers and irreducible project facts that automated checks cannot catch. Done when every enforceable claim has a passing check seen red on a violation, every restatement and newly enforced claim is deleted, and `AGENTS.md` holds only pointers and irreducible facts.

3. **Blinded ablation eval.** Run before keeping any remaining instructions, skills, editor rules, or extra docs. Skip only when steps 1 and 2 left nothing beyond minimal root `AGENTS.md`, or when the repo is a brand-new scaffold with no codebase tasks yet; record the skip reason in the report.
   - **Tasks and rubric.** Pick 1 to 2 representative real tasks from the repo whose scope exercises the text under test, with an objective rubric and automated probe and stress tests.
   - **Pre-registered prune rule.** Commit to the keep threshold before running any replicate (for example: drop the larger text set unless its median score beats the smaller set by at least 2 points).
   - **Isolated replicates.** Run 3 fresh isolated replicates per condition on clean commits (such as separate worktrees) that differ only in the text under test:
     - **A**: full current instructions, skills, rules, and docs.
     - **B**: domain-only instructions (project domain facts and domain docs; generic process prose and skills removed).
     - **C**: minimal root instructions only (0 skills, 0 extra docs).
   - **Leak audit.** Inspect every replicate's transcript to verify which files were actually opened versus files merely sitting in the system prompt.
   - **Blinded grading.** Strip branch names, commit SHAs, and run notes so only diffs and built artifacts remain. Grade every replicate with a separate judge model against the rubric plus the automated probe tests.

   Done when all 3 replicates per condition have finished from clean isolated commits, every transcript has a leak audit of opened versus system-prompt-only files, and every blinded diff and artifact is graded by the separate judge model and probe tests.

4. **Scorecard, prune, and harden.** Report the **scorecard** (per-condition scores, medians, and probe results), which docs and skills were never opened (separating in-scope files that went unread from pointer-disclosed docs whose trigger branch did not fire in the eval tasks), and where extra text hurt or helped. Delete every doc, skill, rule, or instruction block that fails the pre-registered prune rule, and remove its pointer from `AGENTS.md`. Turn every recurring failure mode observed across replicates into a lint rule, type constraint, or test (`docs/lint.md`, `docs/lessons.md`) rather than new prose. Done when the scorecard and leak audit are reported, every item failing the prune rule is deleted, and every recurring failure mode has a mechanical check in place.
