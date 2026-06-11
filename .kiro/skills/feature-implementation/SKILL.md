---
name: feature-implementation
description: Plan and implement a feature or bug fix end-to-end. Use when asked to build, add, fix, refactor, or implement anything in code.
---

# Feature Implementation Skill

## Step 1 — Restate & Define

Restate the task in one sentence. Then list explicit acceptance criteria:

- What must be true when the task is done?
- What must NOT break?
- Any edge cases to handle?

## Step 2 — Explore the Codebase

Before writing a single line:

- Search for related files, functions, and types using grep/ripgrep
- Identify existing patterns (naming, error handling, logging, config access)
- Read every file you will touch — never guess at contents
- Note any shared/framework code that could be affected

Assumption rule: if something is ambiguous, state your assumption in one line and proceed.

## Step 3 — Task List

Output a short numbered task list before starting. Example:

```
1. Add X interface to models/
2. Implement Y in services/
3. Wire Z into handler
4. Add/update tests
```

Get confirmation only if the plan is large or destructive. Otherwise proceed immediately.

## Step 4 — Implement Task by Task

Work through each task sequentially:

- Make surgical diffs — only change what the task requires
- Reuse existing patterns; don't introduce new libraries or abstractions unless necessary
- After each task, run the relevant lint/test command and fix any regressions before moving to the next task
- Never leave a task in a broken state before starting the next

## Step 5 — Done Checklist

Before declaring done, verify every item:

- [ ] All acceptance criteria from Step 1 are met
- [ ] No unrelated code was changed or reformatted
- [ ] `npx tsc --noEmit` (or project lint equivalent) passes with no new errors
- [ ] `npm test` (or project test equivalent) passes with no regressions
- [ ] New logic has test coverage or existing tests were updated to cover it
- [ ] No hardcoded secrets, magic strings, or inline `process.env` outside config
- [ ] Destructive changes (infra, migrations, deletions) were flagged before execution
- [ ] No files committed or pushed (unless explicitly asked)

## Step 6 — Summary

Finish with:

- **Files changed**: list each file and what changed
- **Commands run**: every lint/test/build command executed and the result
- **How to verify manually**: exact steps a human can follow to confirm it works
