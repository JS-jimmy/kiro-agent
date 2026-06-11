---
name: commit
description: "Slash command: stage and commit changes using conventional commits. Never pushes unless asked."
inclusion: manual
---

# /commit

Invoke the `git-workflow` skill to stage and commit the current changes.

## What happens

1. Run `git status` and `git diff --stat` to show what's changed
2. Stage only the relevant files (ask if ambiguous)
3. Write a conventional commit message (`feat:`, `fix:`, `chore:`, etc.)
4. Commit — **do not push**
5. Report the commit SHA and message

## With argument

- `/commit "fix pagination bug in cognitoService"` — use this as the commit description hint
- `/commit push` — commit AND push to the current branch (explicit push permission)

## Reminder

Never commits `dist/`, `.env`, or secrets.
Always follows `.kiro/skills/git-workflow/SKILL.md`.
