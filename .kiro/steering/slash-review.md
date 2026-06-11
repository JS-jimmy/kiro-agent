---
name: review
description: "Slash command: run a code review on the current diff or a specified file/PR."
inclusion: manual
---

# /review

Invoke the `code-review` skill on the current change.

## Default behaviour (no argument)

Run on the current uncommitted diff:
```bash
git diff HEAD
```

## With argument

- `/review src/services/cognitoService.ts` — review a specific file
- `/review HEAD~1` — review the last commit
- `/review main..HEAD` — review all commits on this branch vs. main

## What happens

Load and follow `.kiro/skills/code-review/SKILL.md` in full.
Report findings with 🔴 BLOCKER / 🟡 WARNING / 🟢 SUGGESTION labels.
End with an overall verdict.
