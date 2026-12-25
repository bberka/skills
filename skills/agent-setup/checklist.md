# 10-point agentic development setup checklist

When you stop supervising every tool call, four responsibilities shift from the human to the model, the harness, and the environment:

| Previously (human in the loop) | Now |
| --- | --- |
| Steering | The model + lean instructions |
| Approving | Auto mode classifier |
| Saying no | Deny rules + OS sandbox + cloud isolation |
| Checking | Acceptance tests + `verify` skill + Stop hook + CI + fresh reviewer |
| Starting sessions | You, an orchestrator/Project coordinator, or a schedule/event |

---

## Part 1: Steering

### 1. Lean, high-signal instructions (`CLAUDE.md` / `AGENTS.md`)

- Keep only what an agent cannot see from the codebase, plus exact commands to build, lint, and test.
- Remove:
  - Folder tours and stack descriptions (they go stale; the agent reads the code).
  - "Think hard" / "be thorough" (controlled by effort level).
  - `IMPORTANT` / `MUST` in ALL CAPS (modern models over-apply them).
  - Step-by-step micro-procedures (move real procedures like releases into skills).
  - Old workarounds for older models (test if the mistake still happens).
  - Formatting or style rules a linter or hook can enforce deterministically.
- For every kept rule, state **why** so the model knows its boundaries.
- Any rule that **cannot be broken** belongs in a deny rule, hook, or CI check — keep one plain sentence in `CLAUDE.md` too so auto mode and Project threads still see it.
- Re-run `/doctor prompt-audit` whenever moving to a newer model.

---

## Part 2: Approving and safety

### 2. Auto mode

- Auto mode runs a classifier on actions beyond local project reads/edits, allowing safe operations (tests, lockfile installs) and blocking unrequested destructive actions (force push, `git reset --hard`).
- **Prune old allow rules**: specific rules saved in `.claude/settings.local.json` (like `Bash(git push *)`) bypass the classifier — and match `git push --force`. Inspect via `/permissions` or set `autoMode.classifyAllShell: true` in user settings.
- **Configure trust boundaries** in `~/.claude/settings.json` under `autoMode` (`environment`, `allow`, `soft_deny`, `hard_deny`). Always keep `"$defaults"` in each array so built-in protections are not replaced.
- Use `/auto-mode-setup` to draft and `claude auto-mode critique` to catch ambiguous or redundant rules.
- If you want to keep manual control of pushes, add `Bash(git push *)` to `permissions.ask` in `~/.claude/settings.json` (not in the repo, or cloud sessions will hang waiting for approval).
- Note: `~/.claude/settings.json` does **not** carry over to cloud sessions; state out-of-repo trust in the prompt when needed.

### 3. Deterministic deny rules

- Rule of thumb: **if the agent gets this wrong once, can you undo it?** Reversible code edits stay with the model; irreversible actions get a deny rule in `.claude/settings.json` (repo root).
- Deny rules run *before* the auto mode classifier. Claude Code only reads `.claude/settings.json` from the directory it is started in (start from repo root).
- **Secrets (`Read` rules)**: list gitignored files (`git ls-files --others --ignored --exclude-standard --directory`) and deny every file with secrets. `Read(/.env)` covers only the root file; use `Read(.env)` for nested folders and add `.env.local`, `.env.production`, etc. Put `Read(~/.ssh/**)` and `Read(~/.aws/**)` in `~/.claude/settings.json`.
  - Caveat: `Read` rules block `cat`/`head`/`sed` when the file is named directly, but `grep -r`, `cat .env*`, `source .env`, or a script reading `.env` can still bypass them.
- **Irreversible commands (`Bash` rules)**: block destructive git commands (`git * --hard*`, `git checkout -- *`, `git stash drop *`, `git clean *`, `git restore *`), merges (`gh pr merge *`, `gh api *merge*`), publishes, deploys, and data deletion.
  - Caveat: `Bash` rules match command text only (`git checkout .` or `sh -c '...'` will not match `Bash(git checkout -- *)` and fall through to the classifier).
- **Protect verification (`Edit` rules)**: deny edits to `.claude/hooks/**`, `.claude/settings*.json`, `scripts/check.sh`, and acceptance tests.

### 4. Local OS sandbox

- Deny rules see the command string (`npm test`), not what dependencies or scripts open at runtime. The OS sandbox restricts file reads, writes outside the project, and outbound hosts for everything a shell command spawns, and enforces `Read` deny rules at the OS level.
- Configure in `~/.claude/settings.json`:
  - `sandbox.enabled: true`
  - `sandbox.autoAllowBashIfSandboxed: false` (commands still go through rules + classifier)
  - `sandbox.allowUnsandboxedCommands: false` (strict mode; no silent fallback)
  - `sandbox.failIfUnavailable: true`
  - `sandbox.credentials.envVars`: deny entries for exported shell tokens
  - Optional: `sandbox.network.allowedDomains` and `sandbox.network.strictAllowlist: true`
- Never put the test runner or broad patterns like `docker *` in `sandbox.excludedCommands`.
- Prepare fake test env values before turning it on, and test with `touch ../hello.txt` (must fail).
- **Platform caveats**:
  - Linux / WSL2 require `bubblewrap` and `socat`.
  - **Native Windows does not support the sandbox** — skip this step there.
  - Git over SSH stops working (SSH keys blocked); push manually or use a repo-scoped token.
  - Repo `.claude/settings.json` can weaken sandbox settings — inspect cloned repos before starting a session.
  - Hooks, MCP servers, and built-in file tools run *outside* the sandbox.

### 5. Cloud environments

- A cloud session runs on a disposable Ubuntu machine with a fresh clone — no local `.env`, no SSH keys, and it keeps running when the laptop closes.
- Create one environment per project with four settings:
  1. **Network access**: `Limited` (or `None`). For **private repos**, uncheck *Allow package managers* and list only required domains (including your registry), since public registries/hosts on the default list can be uploaded to by anyone.
  2. **Setup script**: installs missing system packages; must finish in under ~5 minutes to be cached. Note services like Postgres are not running when a session starts — start them in `scripts/check.sh`.
  3. **Environment variables**: non-secret config and fake test values only (the agent can read them).
  4. **Network secrets**: real API keys injected *after* the request leaves the machine so the agent never sees the value; restrict to exact allowed hosts and smallest scope.
- Turn off unneeded account connectors and protect the default branch before real tasks.
- Always push the branch first before `claude --cloud`, or the cloud session clones the default branch without your new hooks/rules.

---

## Part 3: Checking

### 6. Acceptance tests, `verify` skill, and `scripts/check.sh`

- **Acceptance tests first**: before code changes, have the agent write small, outside-in tests that check what could look fine and still be wrong:
  - *End-to-end*: exercises a real user flow.
  - *Property*: generates inputs to break invariants.
  - *Differential*: compares old vs. new code on the same inputs (ideal for migrations).
  - Review every test, commit them, and lock the folder with an `Edit` deny rule (then `git diff` that folder before merging, since cloud sessions have no sandbox).
- **`verify` skill (`.claude/skills/verify/SKILL.md`)**: instructs the agent how to install, start, seed test data, exercise the changed flow, test a failure case, and show output/screenshots headlessly from a fresh clone. Remember it is an instruction and can be skipped unless enforced.
- **`scripts/check.sh`**: fast, deterministic check suite (target <2 minutes) that works on Ubuntu in both cloud sessions and CI from a fresh clone, starts required services if not running, prints a short failure summary, and exits non-zero if anything fails. Move slow suites to CI.

### 7. Stop hook

- Prompting and `/goal` are model-checked and can be lost to compaction. A `Stop` command hook in `.claude/settings.json` deterministically runs `scripts/check.sh` whenever the agent tries to finish.
- Exit code contract:
  - `0`: checks pass; agent may stop.
  - `2`: checks fail; agent reads `stderr` and continues fixing.
  - Any other non-zero exit code (including `1`): treated as a broken hook; agent stops without fixing. Always translate test failures into `exit 2` and print to `stderr` plus a non-empty `stdout` line (`echo "Checks failed"`).
- Gate the hook with `[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0` so local runs do not execute tests outside the OS sandbox.
- Bound retries (e.g. stop after 3 failed tries with a `systemMessage`) so impossible checks do not burn hours; still rely on CI before merging.
- Hooks time out after 10 minutes by default (configurable via `timeout` in seconds).

### 8. CI and repository protection

- Every session ends in a PR, so CI is the universal backstop regardless of how the session ran.
- Run `scripts/check.sh` plus the slow checks on every PR:
  - No `if:` skip condition (a skipped check counts as passed).
  - No deploy secrets on PR workflows (move deploy keys to a GitHub environment restricted to the default branch).
- Add `.github/CODEOWNERS` covering every file that decides what passes (`.github/`, `.claude/`, `scripts/check.sh`, acceptance tests, `REVIEW.md`, package/compiler/lint configs) plus risky application paths.
- Default branch ruleset (and any deploy branch):
  - Require PR, require the CI job by exact name pinned to GitHub Actions, require code owner review (skip only if solo and merge does not auto-deploy), require resolved conversations, require up-to-date branch, dismiss stale approvals, and enforce for admins (remove yourself from bypass).
  - Note: private repos need a paid GitHub plan for branch rules, `CODEOWNERS`, and environments.
- Optional PR auto-fix (`/autofix-pr`): skip in repos where a PR comment can trigger a deploy.

### 9. Fresh automated review and `REVIEW.md`

- Split PR work into three roles: a **fresh agent** finds bugs, the **working agent** fixes them, and **pre-written rules** decide merge eligibility.
- Enable a PR reviewer (Claude Code Review on Team/Enterprise with a spend limit, or `/install-github-app` review workflow; `/code-review` and `/security-review` locally).
- Add a short `REVIEW.md` (and put it in `CODEOWNERS`):
  - Define what "failure" means in this repo (always Important).
  - Require file + line evidence for every behavior claim.
  - Flag pattern-level bugs so all instances get fixed.
  - Skip lockfiles, generated code, and anything CI checks.
  - **Cap nits at 5** so auto-fix + re-review cannot loop endlessly.
  - Note: Code Review reads the merged `REVIEW.md` on the default branch, and leniency lines (like nit caps) only apply when the default branch is protected.
- Tier human review by risk (e.g. docs/copy = 0 after green checks, standard product = 1, risky paths in `CODEOWNERS` = 2).
- Post-PR loop: `/ship` locally (commits, opens PR, reviews, fixes) or Claude Ship on Team/Enterprise (Code Review + PR Steward + Approvals in **observe mode** first, policy file in `CODEOWNERS`, policy must name Code Review).
- Every few weeks, mine the last 50 merged PRs' comments and reverts to turn recurring bugs (2+ occurrences) into tests, lint rules, or one line in `REVIEW.md`.

---

## Part 4: Orchestrating

### 10. Multi-session orchestration and Projects

- One coordinator session splits work into parallel cloud threads, tracks reports, and avoids manual context management.
- **What carries over** across environments:

| Setting | Local machine | Cloud session (1 repo) | Project thread (cloud) |
| --- | --- | --- | --- |
| Root `CLAUDE.md` | Yes | Yes | Yes |
| Auto mode | By default | Usually (check dropdown) | By default |
| Repo deny rules & hooks | Yes | Yes | **No** |
| Repo skills | Yes | Yes | Usually |
| CI on the PR | Yes | Yes | Yes |

- Because Project cloud threads do **not** load `.claude/settings.json` deny rules or hooks:
  - Merge `scripts/check.sh` and `.claude/skills/verify/SKILL.md` to the default branch first.
  - Give the Project cloud environment only secrets and hosts every thread may use.
  - State "done" criteria, off-limits files, and external-action boundaries in Project instructions.
  - Rely on CI, `CODEOWNERS`, and branch protection as the hard enforcement layer.
  - Skip repos where a PR comment can trigger a deploy (auto-fix is on by default in Projects).
- Use `/schedule` for recurring/event-driven sessions and Claude Tag (Team/Enterprise) for Slack-triggered work.

---

## Cross-harness history retention (≥6 months)

Future workflow audits, speedups, and eval loops depend on past transcripts. Check every code agent installed on this machine (and linked/remote machines when reachable):

- **Claude Code**: defaults to pruning session history after 30 days. Set `"cleanupPeriodDays": 180` (or higher) in `~/.claude/settings.json`.
- **Codex, Antigravity, OpenCode, T3 Code, Cursor, and other harnesses**: inspect each harness's config and docs for any session/log retention or auto-prune setting and confirm history is kept for at least 180 days.
- Never print secret values while checking user-level configs; report only which harnesses were found, their retention setting or default, and the exact change needed for any harness below 180 days.
