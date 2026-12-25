---
name: app-optimize
description: "Hunts runtime performance bottlenecks and cloud, database, or API spend in an application, stress-tests every candidate with a skeptic subagent before writing code, and ships one small benchmarked PR per surviving win. Supports standard perf and cost audits, a high-conviction '10x hunt' mode using a fresh subagent primed to find a hidden 10x win, and iterative rounds that stop after two empty rounds. Use when the user asks to speed up an app or codebase, cut cloud or database bills, reduce latency, payload size, or DB round-trips, or run a 10x performance hunt. Don't use for CI pipelines (ci-optimize), agent workflow or tool-call audits (agent-workflow-audit), or dead-code/slop cleanup (unslop-all)."
argument-hint: "[scope, e.g. report only, 10x hunt, database and cost, auto-merge low risk]"
---

# App optimize

Scope: $ARGUMENTS

(If that line is empty or still shows a placeholder, take the scope from the user's message. With no scope given: audit the whole codebase for runtime performance and cost wins, verify candidates with a skeptic subagent, and prepare one small benchmarked PR per surviving win—merging nothing automatically unless the user asks.)

Find what makes users wait or costs money, prove each idea survives skeptical review, and ship small, measured wins one PR at a time.

## Files in this skill

| File | Read it when |
| --- | --- |
| [levers.md](levers.md) | Step 2, always. Where performance bottlenecks and cloud/database spend hide across data access, caching, payloads, logging, jobs, and compute. |

## Ground rules

- **Skeptic before code.** Every candidate finding goes to a fresh skeptic subagent tasked with proving it wrong, negligible, or unsafe. Only surviving candidates get implemented.
- **Measure before and after.** Every shipped PR includes reproducible before/after numbers (latency, query count, payload bytes, memory/CPU, or estimated spend) on the same workload. Drop any change that fails to move the number.
- **One small PR per win.** Keep each surviving win on its own branch/worktree and PR so it is easy to review, benchmark, and revert independently.
- **Hard human gates.** Never auto-merge changes touching **billing, auth or permissions, database migrations, or data deletion**—those always wait for the user. Auto-merge zero-downside, CI-green low-risk wins only when the user explicitly authorized it.
- **Check bills early.** When cloud, database, logging, or API cost is in scope and provider metrics or bills are unreachable, ask the user once up front instead of guessing spend, then proceed with code-level evidence.
- **Bounded rounds.** Stop after **two consecutive rounds** find nothing worth shipping (or when a user-set budget or PR cap is reached).

## Steps

### 1. Map the hot paths and cost drivers

Inspect the repository to identify:
- Entry points, highest-traffic routes/handlers, background/cron jobs, and build/runtime targets.
- Data stores, ORMs/query layers, caches, external APIs, and logging/telemetry pipelines.
- Available benchmarks, load tests, query logs, or provider CLIs/dashboards (read-only). If cost optimization is requested and provider/billing data is unreachable, ask the user concisely for what is missing and continue with static + local profiling.

Done when you can name the stack, top hot paths, cost surfaces, and how you will measure before/after numbers.

### 2. Hunt candidates

Read [levers.md](levers.md) and search the target scope for concrete wins.

- **Standard pass**: inspect data access (N+1s, repeated trips, over-fetching), caching gaps, oversized payloads, noisy logs/telemetry, unnecessary or over-frequent jobs, and hot-loop compute/rendering work. Cite exact `file:line` pointers for every candidate.
- **`10x hunt` mode** (when asked for a 10x hunt, "gaslight" perf hunt, or deep speedup): spawn a fresh subagent on the target area with no prior caveats, primed with the conviction that a hidden 10x speedup exists in the codebase. Require it to profile or trace real hot paths and return concrete algorithmic, architectural, or I/O wins—not micro-nits.

Done when every candidate has a `file:line` location, mechanism, and expected impact.

### 3. Run the skeptic gate

Pass each candidate (facts and `file:line` pointers only, no persuasion) to a fresh **skeptic subagent** (or parallel skeptics for large batches) whose sole job is to disprove it:
- Is this path actually hot or costly, or is it already cached/batched upstream?
- Does the proposed change break an invariant, edge case, consistency guarantee, or external contract?
- Is the gain real, or noise compared to the actual bottleneck?

Drop every disproved candidate and keep a one-line note of why it was rejected so later rounds do not re-propose it.

Done when every candidate is marked **survived** or **disproved** with evidence.

### 4. Rank and gate survivors

Rank surviving wins by **impact** (latency, query/CPU reduction, or monthly spend) and **risk** (`low`, `medium`, `high`). Mark any win touching **billing, auth/permissions, migrations, or data deletion** as **human-gated**.

In `report only` scope, present the ranked table and disproved list now and stop.

Done when every survivor has an impact estimate, risk tier, and gate status.

### 5. Ship one small benchmarked PR per win

For each surviving win (parallelize across isolated worktrees/subagents when available):
1. Record the baseline measurement on `HEAD` (benchmark script, query count, response bytes, profiler output, or log volume).
2. Implement the smallest clean fix on its own branch.
3. Run the repo's test/lint/typecheck suite and re-run the exact same benchmark. If the win does not materialize or tests fail, drop the branch and note why.
4. Open one PR (or keep as a local branch if the user asked not to push) with: what changed, exact before/after numbers, risk tier, and rollback note.
5. Watch CI and address valid review comments until green.
   - If the user explicitly asked to **auto-merge low-risk wins** and the PR is `low` risk, non-gated, and green with no open objections, merge it.
   - Leave all `medium`/`high` risk and human-gated PRs open for the user.

Done when every surviving win in the round is merged, open and green for review, or dropped with measurement evidence.

### 6. Run follow-up rounds until exhausted

If the user asked for iterative optimization (or did not limit to a single pass):
- Spawn a fresh subagent with the list of already-checked areas and rejected ideas, and ask a focused follow-up question (for example: *"How else can we trim database trips, payload sizes, or background spend?"*).
- Run any new candidates through Steps 3–5.
- Stop when **two consecutive rounds** produce nothing worth shipping.

Done when the stopping rule triggers or the user's round/PR limit is reached.

### 7. Report

Summarize in one concise table per group:
1. **Shipped / open PRs**: title, link, before/after numbers, risk tier, and status (`merged` / `ready for review` / `human-gated`).
2. **Disproved or dropped ideas**: one line each so nobody re-investigates them.
3. **Needs a human**: human-gated PRs awaiting review and any provider/billing data that could not be reached.
