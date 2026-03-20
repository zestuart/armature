---
description: "Deploy to production. Pre-flight checks, SAST scan, commit, push, and monitor."
argument-hint: "[commit message (optional)]"
user_invocable: true
---

# /deploy — Deploy to Production

**Model**: Sonnet for the mechanical steps (lint, test, commit, push). If pre-flight
failures need debugging, follow the escalation rule in CLAUDE.md: switch to Opus
after two failed Sonnet attempts.

Deploy the current working tree to production. Every step exists to prevent a bad
deployment. Skipping steps is not an option.

**Core principle**: A missed deployment is always better than an insecure deployment.
If any check fails, stop. Fix the issue. Then try again. Shipping broken or insecure
code creates far more work than the delay of fixing it first.

## Step 0 — Read deployment configuration

Read CLAUDE.md's Deployment section for:
- Deploy branch (default: `main`)
- Deployment method (auto-deploy on push, CI/CD, manual)
- Monitoring command (if configured)

If the Deployment section says "Run /init to configure", tell the user:
> Deployment isn't configured yet. Run /init first, or tell me your deployment
> target and method.

## Step 1 — Pre-flight: lint + type check + tests

Run the full test suite as defined in CLAUDE.md's Testing section.

```
# Run whatever commands are configured in CLAUDE.md Testing section
```

If any step fails, **stop and report the failure**. Do NOT proceed.

## Step 2 — Pre-flight: verify migrations (if applicable)

If the project uses database migrations (Alembic, Prisma, Knex, ActiveRecord, etc.),
check for new migration files and verify the chain is unbroken:

- New migrations should reference the correct parent
- Migration filenames should follow the project's convention

A broken migration chain can crash the application on deploy.

## Step 3 — Pre-flight: check for secrets and large files

```bash
git diff --cached --name-only
git status --short
```

**ABORT** if any of these are staged:
- `.env`, `*.tfvars`, `terraform.tfstate*`, credentials, tokens, private keys
- Files > 10 MB (media, binaries, data dumps)
- Any file matching patterns in `.gitignore` that was force-added

Explain to the user WHY if you abort:
> I found [file] staged for commit. This appears to contain [secrets/large binary].
> Committing this would [expose credentials in git history / bloat the repository].
> I've stopped the deploy. Please unstage this file and try again.

## Step 4 — Pre-flight: dependency check

Verify that all imports in source code are declared in the dependency manifest.
This catches a common issue where code works locally (package installed manually)
but crashes in production (package not in manifest).

**Python** — compare `import` statements against `requirements.txt` or `pyproject.toml`:
```bash
grep -rh "^import \|^from " app/ src/ *.py 2>/dev/null | \
  sed 's/^from \([a-zA-Z0-9_]*\).*/\1/' | sed 's/^import \([a-zA-Z0-9_]*\).*/\1/' | \
  sort -u
```
Cross-reference against the dependency manifest. Ignore stdlib modules.

**Node/JS/TS** — compare `require()`/`import` against `package.json` dependencies:
```bash
grep -rh "require(\|from '" src/ *.js *.ts *.jsx *.tsx 2>/dev/null | sort -u
```

If a dependency is used in code but missing from the manifest:
1. Add it to the manifest with the currently installed version
2. Warn the user:
   > I found that your code uses [package] but it wasn't in [manifest]. I've added
   > it. Without this, the code would crash when deployed — production installs from
   > [manifest], not from your local machine.

## Step 5 — Pre-flight: documentation check

Verify:
1. `CHANGELOG.md` has entries under `[Unreleased]` for the changes being deployed
2. CLAUDE.md is consistent with the current code (spot check — not a full audit)

If the changelog is missing entries, add them before proceeding. Categorise changes
as Added, Changed, Fixed, Security, or Removed per Keep a Changelog format.

## Step 6 — Pre-flight: SAST scan

Run the SAST scanner in diff mode:

```bash
python3 scripts/sast_scan.py --mode diff 2>&1
```

Use a **600-second timeout** (Gemini may need time to think).

**If `GEMINI_API_KEY` is not set** (not in `.env` or environment):
- Tell the user: "SAST scan requires a Gemini API key. Get one free at
  https://aistudio.google.com/apikey and add it to your .env file."
- Do NOT proceed without the scan. Do NOT offer to skip it.
- The ONLY exception: if this is the very first commit in a brand new repository
  with only boilerplate files, note that the scan was skipped for this reason.

**Exit code 0 (no findings)**: Report "SAST scan clean" and continue.

**Exit code 1 (findings)**: This is a **deploy blocker**.
1. Present each finding to the user
2. For each finding, read the referenced code to verify it's genuine
3. Classify as actionable or false positive with brief justification
4. Ask the user for each finding:
   - "Fix and continue" — implement fixes, re-run the scan
   - "Accept risk and deploy" — the user acknowledges the finding explicitly
   - "Abort deploy" — stop entirely

**Exit code 2 (scanner error)**: Report the error. Do NOT proceed without a scan.
Suggest the user check their `GEMINI_API_KEY` and try again.

## Step 7 — Commit

Stage all relevant files (be specific — avoid `git add .`):

```bash
git add <specific files>
```

Commit with a descriptive message. If $ARGUMENTS is provided, use it as the commit
message. Otherwise, analyse the diff and write one.

```bash
git commit -m "$(cat <<'EOF'
<imperative summary>

<optional body explaining why, not what>

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

## Step 8 — Confirm with user

**This is a hard gate.** Do NOT push without explicit user confirmation.

After committing, present a clear summary of what is about to go to production:

> **Ready to deploy.** Here's what will be pushed:
>
> - Commit: `<hash>` — `<message>`
> - Files changed: N
> - Tests: passed
> - SAST: clean
> - Changelog: updated
>
> This push will trigger a production deployment. Shall I proceed?

Wait for the user to explicitly confirm. Acceptable confirmations include clear
affirmatives ("yes", "go", "push it", "deploy", "ship it", etc.).

Do NOT interpret ambiguous responses as confirmation. If unsure, ask again.
The user's explicit intent is what matters — a deployment cannot be undone as
easily as a commit, and the person responsible for the production environment
deserves the final say.

## Step 9 — Push

Only after the user has confirmed in Step 8.

Push to the configured deploy branch:

```bash
git push origin <deploy-branch>
```

If the push fails due to divergence, **do NOT force push**. Report the issue and
ask the user how to proceed.

## Step 10 — Monitor deployment (if configured)

If a monitoring command is configured in CLAUDE.md, run it once to check initial
deployment status. Do NOT poll in a loop — report the status and note how the user
can check progress.

If CI/CD is configured, check the pipeline status:

```bash
# GitHub Actions example
gh run list --limit 1
```

## Step 11 — Post-deploy

1. Update `lessons.md` if anything unexpected happened during the deploy
2. Report summary:
   - Files changed (count)
   - New migrations (if any)
   - Lint/test status
   - SAST status (clean / findings accepted)
   - Commit hash
   - Deployment status

## If something goes wrong after deploy

If the user reports that production is broken after a push, follow this rollback
procedure. Stay calm — this is recoverable.

### Option A — Revert the commit (preferred)

Create a new commit that undoes the changes. This is the safest approach because
it preserves history and can itself be reverted if needed.

```bash
git revert HEAD --no-edit
```

Then push the revert (with user confirmation — Step 8 still applies):
```bash
git push origin <deploy-branch>
```

Explain to the user:
> I've created a new commit that undoes the last change. Your previous code is still
> in the history — nothing is lost. Once the revert is deployed and production is
> stable, we can investigate what went wrong and fix it properly.

### Option B — Revert multiple commits

If the issue spans several commits:
```bash
git log --oneline -10
```

Identify the last known good commit, then revert the range:
```bash
git revert --no-edit <bad-commit>..HEAD
```

### After stabilising

1. Add a `lessons.md` entry documenting what happened
2. Write a test that would have caught the issue
3. Investigate the root cause before re-deploying the change

**Never** use `git reset --hard` or `git push --force` as a rollback mechanism.
These destroy history and can cause data loss for anyone who has pulled the branch.
Reverts are always safer.
