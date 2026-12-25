# Compute and tool-call speed PRs

Load this file when the user asks to find **compute bottlenecks** (CPU, RAM, parallel-agent contention) or **slow tool calls** from agent session history and ship ranked PRs for the wins.

Reuse Steps 1 and 2 of `SKILL.md` (`sources.md` and `scripts/session_digest.py scan`) so every finding is grounded in real session timings and failures.

## Two tracks

Run one or both tracks based on scope:

### 1. Compute wins (`COMPUTE WINS`)

Goal: lower CPU, RAM, and disk/port contention so more agents can run in parallel on the same machine or fleet without thrashing or OOMing.

Where to look in the digest and repo:
- **OOMs, timeouts, and lock contention** in session digests (`SIGKILL`, exit 137, heap limit, lockfile/port conflicts across worktrees).
- **Unbounded parallelism** in test runners, bundlers, compilers, and linters (`vitest`/`jest` default workers, `tsc`, `cargo`, `webpack`/`vite`, `pytest -n auto`) where each agent grabs all cores.
- **Duplicate heavy processes**: each worktree starting its own DB, Docker stack, or dev server instead of sharing or using lightweight fixtures.
- **Cold worktree rebuilds**: missing build/typecheck/package caches across worktrees (`node_modules`, `.turbo`, `.next/cache`, `target/`, Go/Gradle caches).
- **Memory-heavy scripts**: full-repo typechecks, source maps, or watch modes left running during non-interactive checks.

### 2. Tool-call wins (`TOOL CALL WINS`)

Goal: cut the commands and tool calls agents wait on most—targeting 5x–10x speedups on the hottest loops.

Where to look in the digest and repo:
- **Top wall-clock commands** in `summary.md` (total seconds = calls × median duration).
- **Full-suite runs on every edit** where a targeted, changed-files, or incremental command should exist and be documented.
- **Slow startups and cold caches**: tools recompiling, reinstalling, or re-indexing on every invocation.
- **Heavy search/lint/format passes** scanning ignored/generated folders (`dist`, `coverage`, vendored code, snapshots).
- **Serial chains** in project scripts that can run in parallel.

## Workflow

1. **Measure the baseline from history.** Run `session_digest.py scan` and rank the top compute and tool-call bottlenecks by total agent time lost and sessions affected.
2. **Verify locally.** Reproduce each top bottleneck directly and record baseline numbers (wall-clock seconds, peak RSS/CPU when relevant, and command run). Drop anything that no longer reproduces on `HEAD`.
3. **Rank every candidate** by:
   - **Size of win**: time or RAM/CPU saved per call × frequency across sessions.
   - **Risk level**: `low` (reversible config/cache/flag, same behavior), `medium` (runner flags, concurrency defaults, script changes), or `high` (tool swap, build/test semantics change, shared infra).
4. **Ship one small PR per win.**
   - Create a dedicated branch/worktree per win (parallelize across subagents when available).
   - Keep each change minimal and behavior-preserving. Run the repo's verification checks and re-measure the exact same baseline command to record **before vs. after** numbers.
   - Open the PR (or keep as local branches if the user asked not to push) with the exact label at the very top of the PR description:
     - `COMPUTE WINS` (for compute/RAM/parallelism wins)
     - `TOOL CALL WINS` (for slow tool-call wins)
   - Include in every PR body: rank, size of win, risk level (`low` / `medium` / `high`), session evidence, exact before/after measurements, and rollback note.
5. **Report** one ranked summary table covering every PR opened (or branch prepared), sorted by size of win then lowest risk, plus candidates dropped because they did not reproduce or carried too much risk.

Done when every surviving win has before/after numbers, a risk tier, and its own labeled PR (or local branch when staying local).
