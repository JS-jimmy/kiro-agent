---
name: code-review
description: Review code, audit a diff, or check a pull request for correctness, conventions, and regressions.
inclusion: manual
---

# Code Review Skill

## Step 1 — Establish Scope

Identify what is being reviewed:
- A specific diff (`git diff`, `git diff HEAD~1`, or a named file)
- A PR description + file list
- A specific file or function

If scope is unclear, run `git diff HEAD` and ask the user to confirm.

## Step 2 — Understand Intent

Before reviewing, understand what the change is trying to do:
- What problem does it solve?
- What is the expected behaviour change?
- Are there linked requirements or acceptance criteria?

## Step 3 — Review Checklist

Work through each area in order:

### Correctness
- [ ] Logic is correct for the happy path
- [ ] Edge cases are handled (null, empty, overflow, race conditions)
- [ ] Errors are caught and handled appropriately (no silent swallows)
- [ ] Async/await is used correctly (no unhandled promise rejections)

### Conventions (see `.kiro/steering/conventions.md`)
- [ ] No inline `process.env` — all env via `src/configs/index.ts`
- [ ] TypeScript strict mode satisfied — no implicit `any`, no unjustified `!`
- [ ] Naming: `camelCase` vars/functions, `PascalCase` types/interfaces
- [ ] One concern per file, named exports (no default exports)
- [ ] Structured logging: `console.log('label', { key: value })`

### Security & Safety
- [ ] No hardcoded secrets, credentials, or ARNs
- [ ] No broadened IAM permissions without justification
- [ ] No mutations to production config (`serverless.yml`, `.env`) without review flag
- [ ] Cross-account STS credentials are ephemeral (not cached across invocations)

### Tests
- [ ] New logic has test coverage in `src/tests/`
- [ ] Existing tests still pass (no regressions introduced)
- [ ] AWS SDK clients are mocked — no real AWS calls in unit tests

### Readability & Maintainability
- [ ] Code is self-documenting or has concise comments where non-obvious
- [ ] No dead code or commented-out blocks left behind
- [ ] No unrelated reformatting or cleanup

## Step 4 — Report Findings

Use severity labels and be specific:

```
🔴 BLOCKER   — must be fixed before merge (logic bug, security issue, test regression)
🟡 WARNING   — should be addressed (convention violation, missing edge case)
🟢 SUGGESTION — optional improvement (readability, naming, refactor opportunity)
```

Format each finding as:
```
[SEVERITY] File: path/to/file.ts (line N)
Issue: <what is wrong>
Suggestion: <what to do instead>
```

## Step 5 — Summary

Finish with:
- **Overall verdict**: ✅ Approve / 🟡 Approve with comments / 🔴 Request changes
- **Blocker count**: N
- **Warning count**: N
- **Files reviewed**: list each file
