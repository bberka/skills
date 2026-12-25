# Templates for agent setup

Adapt these templates to the repository's stack, team names, and paths. Check settings keys against the user's current Claude Code docs before applying.

---

## 1. Bounded cloud-only Stop hook (`.claude/hooks/on-stop.sh`)

Runs `scripts/check.sh` when Claude tries to finish in a cloud session. Exits `0` on pass, `2` with stderr output on fail, and stops retrying after 3 consecutive failures.

```bash
#!/bin/bash
# .claude/hooks/on-stop.sh

# Only run in a cloud session (local hooks run outside the OS sandbox)
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# Checks pass -> allow Claude to stop
if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then
  rm -f /tmp/check.tries
  exit 0
fi

# Still failing after three tries -> stop and surface a notice
echo try >> /tmp/check.tries
if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi

# Show Claude what failed and send it back to fix it
echo "scripts/check.sh failed:" >&2
tail -n 80 /tmp/check.log | tail -c 8000 >&2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
echo "Checks failed"
exit 2
```

Keep the final `echo "Checks failed"` on stdout: if stdout is empty and stderr contains `"no such file"` from a test failure, Claude Code can mistake it for a missing hook script.

---

## 2. Repo settings (`.claude/settings.json`)

Add `permissions.deny` **last** (in one edit) so the Edit rules do not block your own edits during setup. Adjust `.env*`, deploy/publish commands, and acceptance test paths to match the repo.

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]
          }
        ]
      }
    ]
  },
  "permissions": {
    "deny": [
      "Read(/.env)",
      "Read(/.env.local)",
      "Read(.env)",
      "Edit(/.claude/hooks/**)",
      "Edit(/.claude/settings*.json)",
      "Edit(/scripts/check.sh)",
      "Edit(/tests/acceptance/**)",
      "Bash(git * --hard*)",
      "Bash(git checkout -- *)",
      "Bash(git stash drop *)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)",
      "Bash(gh api *merge*)"
    ]
  }
}
```

---

## 3. User-level settings snippet (`~/.claude/settings.json`)

Hand this to the user to merge into their personal settings (never write to `~/.claude/settings.json` unasked). Omit `sandbox` on native Windows. Always keep `"$defaults"` in `autoMode` arrays.

```json
{
  "cleanupPeriodDays": 180,
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)"
    ],
    "ask": [
      "Bash(git push *)"
    ]
  },
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: the <org> org on GitHub and every repo under it"
    ],
    "allow": [
      "$defaults",
      "Deploying <org>/<repo> to staging is fine, it resets nightly"
    ],
    "soft_deny": [
      "$defaults",
      "Deploying <org>/<repo> to production needs an explicit request"
    ],
    "hard_deny": [
      "$defaults",
      "Never send our code to third-party review services"
    ]
  },
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "credentials": {
      "envVars": [
        { "name": "YOUR_TOKEN_NAME", "mode": "deny" }
      ]
    }
  }
}
```

---

## 4. Review instructions (`REVIEW.md`)

Keep it short and owned in `.github/CODEOWNERS`.

```markdown
# Review instructions

Failure in this repo means <the worst thing a bug can cause here, e.g. "someone sees another user's data">. That's always Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When <risky area> changes, check <what broke there before>.
- Skip lockfiles, generated code, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
```

---

## 5. Code owners (`.github/CODEOWNERS`)

Cover every file that decides what passes, plus risky application paths.

```text
# .github/CODEOWNERS
/.github/            @<org>/<team>
/.claude/            @<org>/<team>
/scripts/check.sh    @<org>/<team>
/REVIEW.md           @<org>/<team>
/tests/acceptance/   @<org>/<team>
/package.json        @<org>/<team>
/tsconfig.json       @<org>/<team>
```

---

## 6. First unattended cloud task (`prompt.txt`)

Run with `claude --cloud "$(cat prompt.txt)"` after pushing the branch.

```text
<What needs to happen, why, and what is out of scope.>

You're done when scripts/check.sh passes, including the tests in <acceptance-folder>. Those tests check the work, so solve the real problem and not just the cases they cover.

I won't be around, so make the small decisions yourself and commit as you go. If you can't reach something you need or a test looks wrong, push what you have and tell me what's blocking you.

Open a PR with how you tested it and the output, the decisions you made, the risk, and how to revert it. Leave the merge to me.
```

---

## 7. Project instructions (for Projects / orchestrated threads)

```text
This project is for <what it covers, and in which repo>.

You're done when scripts/check.sh passes and you've followed .claude/skills/verify/SKILL.md. Include the output when you report back.

<These tests and files> are off limits, because they decide what passes. If one looks wrong, or you can't reach something you need, stop and say what's blocking you instead of working around it.

Ask me before <anything that leaves the repo, like a deploy or a message>. Open a PR when you're done.
```

---

## 8. Periodic review-mining prompt (run locally)

Run every few weeks on your local machine (where `gh` works) to turn recurring bugs into automated checks:

```text
I want to stop the same bugs from getting through twice. Use gh to go through the review comments and reverts on our last 50 merged PRs, and find the problems that came up in at least two of them.

For each one that CI or REVIEW.md doesn't cover yet, propose a test or a lint rule, or one line for REVIEW.md if those can't catch it. Link the PRs, and just give me the list for now.
```
