---
name: agent-setup
description: "Optimizes a repository and its agent harness for safe, unattended, long-running agentic development sessions (local, cloud, and orchestrated multi-session threads). Audits 10 setup areas across steering, approving, checking, and orchestrating plus cross-harness history retention (6+ months): instruction hygiene, auto mode, deterministic deny rules, OS sandboxing, cloud environments, acceptance tests and verify skills, fast check scripts with bounded Stop hooks, CI and CODEOWNERS protection, automated PR review with REVIEW.md, and Projects instructions. Builds and verifies the repo-side changes on a new branch and hands off exact snippets for user settings, GitHub rules, and cloud setup. Use when the user asks to optimize a repo for agentic development, set up Claude Code or long-running/unattended/cloud sessions, preserve agent history across harnesses, harden agent permissions/hooks/CI, or apply modern Claude Code best practices. Don't use to only shrink or split AGENTS.md with a size budget (agent-docs does that) or to audit past session logs (agent-workflow-audit does that)."
argument-hint: "[scope, e.g. audit only, history retention, hooks and CI only, cloud setup, full setup]"
---

# Agent setup

Scope: $ARGUMENTS

(If that line is empty or still shows a placeholder, take the scope from the user's message. With no scope given: audit all 10 areas, fix the agreed repo-side gaps on a new branch, verify the checks in a fresh clone, and hand off the remaining user/GitHub/cloud steps.)

Modern coding agents can run for hours without a human approving every step. When you step out of the loop, the model, the harness, and the environment have to take over steering, approving, saying no, checking, and orchestrating. This skill audits your current setup against those 10 areas, implements the repo-side guardrails and checks, proves they work in a clean clone, and gives you the exact snippets for everything that lives outside the repo.

## Files in this skill

Paths are relative to the folder that holds this file. Read each file when its step says to.

| File | Read it when |
| --- | --- |
| [checklist.md](checklist.md) | Steps 1 and 2, always. The 10-point setup standard across steering, approving, checking, and orchestrating, plus what carries over between local, cloud, and Project threads. |
| [templates.md](templates.md) | Steps 3, 4, and 6. Ready-to-adapt templates for `on-stop.sh`, `.claude/settings.json`, `~/.claude/settings.json`, `REVIEW.md`, `CODEOWNERS`, `prompt.txt`, Project instructions, and review mining. |

## Ground rules

- **Never put secrets in the transcript.** Leave `~/.claude.json`, `.env*`, and key files closed. For `~/.claude/settings.json` and `.claude/settings.local.json`, inspect only top-level keys and rule counts (e.g. with `jq` or a small read-only script), never raw secret values.
- **Check against current harness docs.** Claude Code settings and flags evolve fast. Check the installed Claude Code version and current docs when configuring `autoMode`, `sandbox`, `hooks`, or `permissions`; if the docs disagree with a template here, follow the docs and tell the user.
- **A small setup the user understands beats a complete one.** Propose what to fix and what to skip. Do not add guardrails that do not fit the user's plan, OS, or workflow.
- **Apply deny rules last, in one edit.** Deny rules in `.claude/settings.json` take effect immediately and can block your own edits to hooks, settings, scripts, and tests.
- **Never work around a block.** If a check, permission, or environment constraint blocks you, stop and tell the user what is blocking you instead of bypassing it.
- **Leave user-level and external settings to the user.** Do not edit `~/.claude/settings.json`, push branches, change GitHub branch protection, or create cloud environments unless the user explicitly asks; give exact snippets and steps instead.

## Steps

### 1. Audit the current setup

Read [checklist.md](checklist.md). Inspect the repository and local environment read-only:

- Installed Claude Code version (`claude --version` if present) and OS (note native Windows, where the local sandbox is unavailable).
- Agent instructions: `CLAUDE.md`, `AGENTS.md`, `.claude/rules/`, `.claude/skills/`, `.claude/hooks/`, `.claude/settings.json`.
- Gitignored files that may hold secrets (`git ls-files --others --ignored --exclude-standard --directory`) — list filenames only, do not read them.
- User/local settings structure only: check keys and rule counts in `~/.claude/settings.json` and `.claude/settings.local.json` without printing secret values. Leave `~/.claude.json` closed.
- History retention across installed harnesses (Claude Code, Codex, Antigravity, OpenCode, T3 Code, Cursor, etc. — and linked/remote machines if reachable): check whether session history is preserved for at least 180 days (6 months), noting defaults such as Claude Code's 30-day `cleanupPeriodDays`.
- How tests, lint, build, and CI run (`package.json`, `Makefile`, `.github/workflows/`, `scripts/`, `README.md`).
- Repo protections: `.github/CODEOWNERS`, `REVIEW.md`, and default-branch protection rules (`gh api` read-only if `gh` is signed in).

Present:
1. One short table covering all 10 points from [checklist.md](checklist.md): what exists, what is missing, and what does not apply.
2. The three riskiest gaps and why they matter most for this repo.

In `audit only` scope, stop here.

Done when the 10-point table and top three gaps are shown to the user without having opened any secret file.

### 2. Ask what cannot be inferred

Ask only what you could not determine from the repo, concisely and with your best guess for each:

1. **Plan and harness**: which Claude plan they are on (Pro/Max/Ultra vs. Team/Enterprise) and whether they use cloud sessions or Projects.
2. **Irreversible actions**: commands in this repo that cannot be undone (publish, deploy, migrate, delete data).
3. **Risky paths and reviewers**: which paths need human review, who reviews (or if solo), and whether a merge or PR comment can trigger a deploy.
4. **First task**: if they have a first unattended task in mind, what it is and what "done" means for it.

Then propose a concrete list of what to fix now and what to skip, and wait for agreement before editing.

Done when the user confirms the scope of changes to make.

### 3. Build the steering and checking layer

Check that the working tree has no uncommitted changes (or confirm how the user wants to handle them), then create a new branch. Work riskiest-first. For each change, explain in two sentences what it protects against, show the diff, and commit once the user agrees.

Read [templates.md](templates.md) for the templates. Depending on the agreed scope:

1. **Clean up instructions (`CLAUDE.md` / `AGENTS.md`)**: keep only what cannot be inferred from code plus exact test/build commands. Remove folder tours, ALL CAPS emphasis, and stale workarounds; explain *why* on kept rules. List hard rules ("never", "always", "must") and classify each as deny rule, hook, CI check, or judgment call (keep one plain sentence in `CLAUDE.md` too so auto mode and Project threads see it). If the repo needs a full doc restructure and CI size budget, suggest running `agent-docs`.
2. **Acceptance tests (when a first task is scoped)**: write small, outside-in tests (E2E, property, or differential) for what could look fine and still be wrong. Show which ones fail today and why, let the user review every test, and commit them before any implementation.
3. **Verification skill (`.claude/skills/verify/SKILL.md`)**: document exact commands to install, start, seed test data, exercise a change, test a failure path, and capture output/screenshots headlessly from a fresh clone with test data only.
4. **Fast check script (`scripts/check.sh`)**: runs on Ubuntu in both cloud sessions and CI from a fresh clone; installs dependencies and starts services only when needed; runs fast checks (typically under 2 minutes); ends with a short summary of what failed and exits non-zero on failure. Tell the user which slow checks were left for CI.
5. **Review guide (`REVIEW.md`)**: short file stating what failure means in this repo, requiring file and line evidence, flagging recurring patterns, skipping what CI checks, and capping nits at five to prevent infinite review loops.

Done when the agreed steering and checking files are committed on the branch.

### 4. Wire deterministic enforcement

Still on the same branch, using [templates.md](templates.md):

1. **Stop hook**: add `.claude/hooks/on-stop.sh` (cloud-only via `CLAUDE_CODE_REMOTE=true`, runs `scripts/check.sh`, exits `0` on pass, exits `2` with stderr summary on fail, stops retrying after 3 tries with a `systemMessage`) and register the `Stop` command hook in `.claude/settings.json`.
2. **CI workflow & `CODEOWNERS`**: ensure CI runs `scripts/check.sh` plus the slow checks on every PR with no skip conditions and no deploy secrets. Add or update `.github/CODEOWNERS` to cover `.github/`, `.claude/`, `scripts/check.sh`, acceptance tests, `REVIEW.md`, build/lint configs, and the user's risky paths. Name the exact CI job to require in branch protection.
3. **Deny rules (last, in one edit)**: add `permissions.deny` to `.claude/settings.json` for:
   - `Read` rules for gitignored secret files (root and nested `.env*` as needed).
   - `Bash` rules for destructive git/merge/publish/deploy/delete commands (note which equivalent invocations a text-based Bash rule does not match).
   - `Edit` rules protecting `.claude/hooks/**`, `.claude/settings*.json`, `scripts/check.sh`, and any acceptance test folder.

Done when the hook, CI, `CODEOWNERS`, and deny rules are committed on the branch.

### 5. Verify in a fresh clone

Prove the checks work without relying on local gitignored files or state:

- Clone the branch into a temporary directory (`git clone --branch <branch> . <tmp>`).
- On Linux/Ubuntu/macOS where the stack runs locally, run `.claude/hooks/on-stop.sh` with `CLAUDE_CODE_REMOTE=true` and `CLAUDE_PROJECT_DIR=<tmp>`:
  1. Once as is — verify exit code `0`.
  2. Once with a deliberately broken test — verify exit code `2` and stderr output showing the failure.
  3. Clean up `/tmp/check.tries`, `/tmp/check.log`, and the temp clone. Use only fake secrets; never run commands that publish, push, or deploy.
- If the local OS cannot run the Ubuntu-targeted script (for example native Windows), say so and give the user a short prompt to run the same pass/fail verification in a cloud session.

Done when exit codes `0` and `2` are demonstrated (or the cloud verification prompt is provided when local OS differs).

### 6. Hand off what only the user can finish

End with a concise, copy-pasteable handoff grouped by where the user acts:

1. **Local CLI commands to run**: `/doctor prompt-audit`, `/permissions` (prune old allow rules, confirm new deny rules load), `/auto-mode-setup` + `claude auto-mode critique`, `/hooks`, `/sandbox` (skip on native Windows), `/install-github-app` (or Team/Enterprise Code Review).
2. **`~/.claude/settings.json` snippets**: `cleanupPeriodDays` (≥180 days so future audits and evals have history), `autoMode` (keeping `"$defaults"`), strict `sandbox` config with `credentials.envVars` for shell tokens, home-folder `Read` deny rules (`~/.ssh/**`, `~/.aws/**`), optional `permissions.ask` for `Bash(git push *)`, plus any retention settings needed for other installed harnesses (Codex, Antigravity, etc.).
3. **GitHub settings**: default branch ruleset (require PR, named CI check pinned to GitHub Actions, code owner review unless solo, resolved conversations, up-to-date branch, enforced for admins), deploy secrets moved to a default-branch-only environment, and whether to enable PR auto-fix.
4. **Cloud environment values**: network mode (`Limited`, uncheck Allow package managers for private repos), exact allowed domains, setup script (<5 min), fake env vars, and network secrets with minimal scope.
5. **First task & orchestration**: ready-to-edit `prompt.txt` for `claude --cloud`, Project instructions (noting that cloud threads do not load repo deny rules or hooks), and the periodic PR-mining prompt for turning recurring bugs into tests, lint rules, or `REVIEW.md` lines.
6. **Not checked**: list anything you could not inspect (for example, `gh` not signed in, private org settings, or cloud execution).

Done when the branch is verified and the handoff covers every remaining manual step.
