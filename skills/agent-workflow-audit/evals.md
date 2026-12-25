# History-to-evals optimization loop

Load this file when the user asks to turn recurring session failures into reproducible **evals** and iterate on `AGENTS.md`, `CLAUDE.md`, skills, tools, or system prompts to raise the pass rate.

Reuse Steps 1 and 2 of `SKILL.md` (`sources.md` and `scripts/session_digest.py scan`)—plus linked/fleet thread tools when available—to collect real failure cases.

## Ground rules

- **Confirm red before fixing.** An eval case that passes on the first baseline run does not reproduce the real failure. Tighten the prompt/fixture or drop it.
- **Test the real harness.** Run the user's actual local agent CLI (for example `claude -p`, `codex exec`, or whatever harness they requested) so the eval exercises real tool calls, skills, `AGENTS.md`/`CLAUDE.md`, and system prompts—and uses their configured subscription/CLI directly.
- **Isolate every run.** Run each eval case in a fresh temporary worktree or copied fixture directory so runs cannot leak edits, caches, or git state into each other or the user's working tree.
- **One lever per iteration.** Change one cohesive thing per round (a rule line, a skill step, a tool script/output, or a prompt section) so you know what moved the score. Keep only changes that improve the score without regressing passing cases.
- **Respect time and token budgets.** Parallelize independent eval cases, cap per-case timeouts, and stop cleanly when the target score is met, the user's time budget expires, or two consecutive iterations produce no gain.

## Steps

### 1. Mine recurring failure cases

From `summary.md`, `prompts.md`, and session digests (across all reachable machines/stores):
- Select 5–15 distinct failure patterns that recurred across sessions (or caused high-cost rework): wrong commands, missed edge cases, broken conventions, ignored skills, misread tool output, bad edits, skipped verification.
- For each case, record the session IDs, the user ask that triggered it, the repo state/area involved, and the exact failure mode.

Done when each selected case has session evidence and a clear pass/fail definition.

### 2. Build a simple, editable eval harness

Create a self-contained eval folder (in the repo on a branch if the user wants to keep it, or in `<scratch>/evals` otherwise):

```text
evals/
  runner.<py|mjs|sh>     # runs cases in parallel via the local agent CLI
  cases/
    01-<slug>/
      prompt.txt         # minimal real-world ask stripped of unrelated history
      setup.sh           # optional: checks out base commit or seeds minimal fixture
      grade.<sh|py|mjs>  # deterministic check (exit 0 = pass, non-zero = fail)
      notes.md           # source session IDs + original failure description
```

Include the exact harness context under test—`AGENTS.md`/`CLAUDE.md`, project skills, scripts/tools, and any custom system prompt—so editing them and re-running `runner` is a single command. Prefer deterministic graders (tests, typecheck/lint, command/diff assertions, tool-call trace checks) over subjective LLM grading; use a rubric grader only when no deterministic check exists.

Done when `runner` executes one case end to end in an isolated directory and prints pass/fail plus failure reason.

### 3. Confirm baseline failures (red)

Run the full eval suite in parallel against the **unmodified** rules, skills, tools, and prompts (run flaky cases 2–3 times if needed to measure baseline pass rate).

- Verify that the cases fail in the same way they failed in real sessions.
- If a case passes at baseline, either its fixture is too easy (restore the missing trap from the original session) or the issue is already fixed—drop it from the active suite.

Record the **baseline score** (`passed / total` and per-case results).

Done when every active eval case reproduces its real-world failure at baseline.

### 4. Iterate to raise the score (green)

Loop until the score hits the target, the time budget is reached, or two consecutive rounds show no improvement:

1. Read the failing eval transcripts/outputs and diagnose the root cause (unclear/missing rule, bloated/buried instruction, weak skill trigger, noisy/misleading tool output, missing helper script).
2. Apply the highest-rung fix (tool/script fix > deterministic check > skill update > rule/prompt edit) to the editable harness files.
3. Re-run the full eval suite in parallel to verify the target cases now pass **and** previously passing cases did not regress.
4. Keep the change if the score improved (or stayed equal with fewer tokens/turns); revert if it regressed or did nothing. Commit each kept improvement on the working branch with the before/after score in the commit message.

Done when the stopping condition is reached and the final suite run is recorded.

### 5. Report

Present:
1. **Scorecard**: baseline vs. final pass rate overall and per case (table).
2. **Kept changes**: each edit to `AGENTS.md`/skills/tools/prompts and which cases it fixed.
3. **Dropped/remaining failures**: cases still failing and why (e.g. model limit vs. missing repo tooling).
4. **How to re-run**: the exact command to run the eval suite after future edits or model upgrades.
