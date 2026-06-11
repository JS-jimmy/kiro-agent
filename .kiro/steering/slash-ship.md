---
name: ship
description: "Slash command: end-to-end ship flow — check (type + test), review, commit. Stops before deploy and asks."
inclusion: manual
---

# /ship

End-to-end workflow: quality gate → review → commit. Stops before any deploy and asks for explicit approval.

## Steps (in order)

### 1. Quality Gate (`/check`)
```bash
npx tsc --noEmit   # must pass — fix errors before proceeding
npm test           # must pass — fix failures before proceeding
```

If either fails → **stop here**, report failures, do not proceed.

### 2. Self-Review (`/review`)
Run a code review on `git diff HEAD` (everything staged/unstaged).
- Fix any 🔴 BLOCKER issues before proceeding
- Report 🟡 WARNINGs and ask if user wants to fix them before shipping

### 3. Commit (`/commit`)
Stage and commit using conventional commits.
- Summarise all changes into a clear commit message
- Do **not** push yet

### 4. Deploy Gate (always stop here)
```
⚠️  Ready to deploy. Confirm:
- Stage: [dev / prod]?
- Command: npm run deploy (dev) OR npm run deploy:prod (prod)?

Type "deploy dev" or "deploy prod" to proceed, or "done" to stop here.
```

**Never run deploy commands without this confirmation.**

## Fast path

`/ship` with no failures → commits and stops, asking for deploy confirmation.
`/ship deploy dev` → runs all steps including `npm run deploy` (dev stage only).
`/ship deploy prod` → runs all steps including `npm run deploy:prod` — ⚠️ **PRODUCTION**.
