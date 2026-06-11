---
name: git-workflow
description: Commit, branch, push, or open a PR. Follows conventional commits and never pushes without explicit instruction.
inclusion: manual
---

# Git Workflow Skill

## Hard Rules

- **Never commit or push** unless the user explicitly asks
- **Never force-push** to a shared/main branch
- **Never commit secrets**, `.env` files, or `dist/`

## Step 1 — Understand the Request

Clarify what the user wants:
- Stage + commit only?
- Create a new branch first?
- Push after committing?
- Open a PR?

State your interpretation in one line before acting.

## Step 2 — Inspect Current State

```bash
git status          # what's changed?
git diff --stat     # summary of changes
git log --oneline -5   # where are we?
```

## Step 3 — Confirm Branch

- If on `main` or `master` and committing a feature/fix: create a new branch first
  ```bash
  git checkout -b feat/short-description
  ```
- If on a feature branch: proceed directly

## Step 4 — Stage Changes

Stage only the files relevant to the task:
```bash
git add path/to/file1 path/to/file2
# Never: git add -A or git add . without reviewing what's included
```

Review the staged diff before committing:
```bash
git diff --cached --stat
```

## Step 5 — Write the Commit Message

Use **Conventional Commits** format:

```
<type>(<scope>): <short description>

[optional body — what and why, not how]

[optional footer — breaking changes, closes #issue]
```

**Types:**
| Type | When to use |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `chore` | Maintenance, deps, config |
| `refactor` | Code restructure (no behaviour change) |
| `test` | Adding or updating tests |
| `docs` | Documentation only |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |

**Scope examples:** `cognito`, `s3`, `config`, `handler`, `csv`, `tests`

**Example:**
```
feat(cognito): add pagination support for ListUsers

Adds a loop over ListUsers pages to ensure all users are exported
regardless of pool size. Previously, only the first page was returned.

Closes #42
```

## Step 6 — Commit

```bash
git commit -m "type(scope): short description"
# or for multi-line:
git commit
```

## Step 7 — Push (only if asked)

```bash
git push origin <branch-name>
# For new branches:
git push -u origin <branch-name>
```

⚠️ **Confirm with the user before pushing.** State the branch and remote target.

## Step 8 — PR (only if asked)

If opening a PR via GitHub CLI:
```bash
gh pr create --title "feat(scope): description" --body "..." --base main
```

Include in the PR body:
- What the change does (2-3 sentences)
- How to test it
- Any deployment notes

## Step 9 — Summary

Report:
- **Branch**: name
- **Commits**: list each commit SHA + message
- **Pushed**: yes/no
- **PR**: URL if created
