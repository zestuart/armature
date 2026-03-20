---
description: "Diagnose and fix problems. Use when something is broken, confusing, or not working as expected."
user_invocable: true
---

# /fix — Diagnose and Fix

**Model**: Start with Sonnet. If two attempts fail to resolve the issue, escalate to
Opus and remain on Opus until the problem is confirmed resolved.

When something goes wrong, this skill provides a structured path to recovery. It is
designed for moments when you're not sure what happened or where to start.

## Step 1 — Gather context

Collect diagnostic information before attempting any fix. Run these checks:

```bash
# What's the current state of the working tree?
git status --short

# Are there recent changes that might have caused this?
git log --oneline -5

# Is the environment healthy?
# (adjust per project — check CLAUDE.md Testing section for commands)
```

Also check:
- Is there an error message from the user? Read it carefully.
- Are there failing tests? Run the test suite.
- Are there missing dependencies? (See Step 3.)
- Is the `.env` file present and populated?

## Step 2 — Identify the problem category

Classify what's happening:

| Category | Signs | Approach |
|----------|-------|----------|
| **Syntax/type error** | Linter or type checker fails | Read the error, fix the code |
| **Missing dependency** | `ModuleNotFoundError`, `Cannot find module` | Install and add to manifest |
| **Environment issue** | Works nowhere, or "it worked before" | Check .env, venv, node version |
| **Git confusion** | Merge conflicts, detached HEAD, diverged branches | Explain state, offer safe resolution |
| **Test failure** | Tests were passing, now they're not | Identify which commit broke them |
| **Deploy failure** | Push succeeded but production is broken | See rollback guidance in `/deploy` |
| **Unknown** | None of the above | Read logs, recent changes, ask the user |

## Step 3 — Check dependencies

A common citizen-developer issue: code imports a package that isn't in the dependency
manifest. Check for this:

**Python**:
```bash
# Find imports in source code
grep -rh "^import \|^from " app/ src/ *.py 2>/dev/null | sort -u

# Compare against requirements
cat requirements.txt 2>/dev/null || cat pyproject.toml 2>/dev/null
```

**Node/JS/TS**:
```bash
# Find requires/imports in source code
grep -rh "require(" src/ *.js *.ts 2>/dev/null | sort -u
grep -rh "from '" src/ *.js *.ts 2>/dev/null | sort -u

# Compare against package.json
cat package.json 2>/dev/null
```

If there's a mismatch, install the missing package AND add it to the manifest.
Explain to the user:
> I found that your code uses [package] but it's not listed in [manifest file].
> I've installed it and added it to [manifest] so it will work when deployed too.
> This is important because production installs packages from [manifest], not from
> your local machine.

## Step 4 — Fix the issue

Apply the fix. Be specific about what you're changing and why.

After fixing:
1. Run the test suite to verify the fix doesn't break anything else
2. If the fix works, add a `lessons.md` entry:

```markdown
## YYYY-MM-DD — Brief title

**What happened**: [description]
**Root cause**: [why it happened]
**Fix**: [what was done]
**Prevention**: [test added / check added / process change]
```

3. If a test could have caught this, write one

## Step 5 — Explain what happened

Tell the user, in plain language:
- What went wrong
- Why it happened
- What you did to fix it
- How to prevent it next time

Do not assume technical knowledge. If the user is a citizen developer, phrases like
"the import wasn't in your requirements.txt" need context: explain that requirements.txt
is the list of packages that production installs, and that it's separate from what's
installed locally.

## Step 6 — If you can't fix it

If two attempts fail:
1. Escalate to Opus (per the model selection guidance in CLAUDE.md)
2. If Opus also can't resolve it, be honest:

> I wasn't able to fix this. Here's what I've tried and what I think is happening:
> [summary]. You might want to [ask for help / check documentation / try a different
> approach].

Never pretend a problem is fixed when it isn't. A clear "I don't know" is more
valuable than a confident wrong answer.
