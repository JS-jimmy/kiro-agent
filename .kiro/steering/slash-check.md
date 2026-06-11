---
name: check
description: "Slash command: quick health check — type-check, lint, and test. Reports pass/fail with counts."
inclusion: manual
---

# /check

Run the full quality gate for this project and report results.

## Commands run (in order)

```bash
# 1. Type-check
npx tsc --noEmit

# 2. Tests
npm test
```

Run from `beautycrew-user-exporter/`.

## Reporting format

```
## Health Check Results

| Check       | Status  | Details                   |
|-------------|---------|---------------------------|
| TypeScript  | ✅ Pass | 0 errors                  |
| Tests       | ✅ Pass | 42 passed, 0 failed       |

Overall: ✅ Clean
```

If anything fails:
- List each error with file and line number
- Indicate whether the failure was pre-existing or newly introduced
- Offer to fix auto-fixable issues

## When to use

Run `/check` before committing, before reviewing a PR, or after a large refactor to confirm nothing is broken.
