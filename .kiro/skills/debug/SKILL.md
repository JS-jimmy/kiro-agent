---
name: debug
description: Debug a failing test, runtime error, or unexpected behaviour. Reproduce → Isolate → Hypothesise → Verify → Fix → Confirm.
inclusion: manual
---

# Debug Skill

## The Loop: Reproduce → Isolate → Hypothesise → Verify → Fix → Confirm

Never skip steps or jump to fixing before you can reproduce and isolate.

## Step 1 — Reproduce

Get the exact failure:
- Run the failing command/test and capture the full output:
  ```bash
  npm test -- --verbose 2>&1
  # or
  npx ts-node scripts/runFullLoad.ts 2>&1
  ```
- Copy the exact error message, stack trace, and line numbers
- Identify: is this a **compile error**, **runtime error**, or **wrong output**?

## Step 2 — Isolate

Narrow down the blast radius:
- Which file, function, or module is the origin of the failure?
- Is it environment-specific (local vs. Lambda vs. cross-account)?
- Is it data-specific (specific user, specific page, specific S3 key)?
- Run a minimal reproduction if possible:
  ```bash
  npx tsc --noEmit                # type errors only
  npm test -- --testNamePattern="specific test name"
  ```

## Step 3 — Hypothesise

State your hypothesis in one sentence before looking at code:
> _"I think X is happening because Y"_

Then read the relevant source code to confirm or refute it. **Never guess-and-patch.**

Common failure patterns in this codebase:
- **Cross-account STS**: credentials expired or role ARN wrong → check `src/configs/index.ts`
- **Cognito pagination**: only first page returned → check `NextToken` loop in `cognitoService.ts`
- **S3 key wrong**: key prefix hardcoded somewhere → grep for `BeautyCrewDatabase` outside `config`
- **Type error**: non-null assertion (`!`) on a value that can actually be undefined
- **Test mock mismatch**: AWS SDK mock not matching the actual call signature

## Step 4 — Verify the Hypothesis

Confirm your hypothesis without changing production code yet:
- Add a `console.log` temporarily to trace values
- Inspect the diff between expected and actual output
- Check git history: `git log --oneline -10 -- path/to/file.ts`
- Check if a recent change introduced this: `git diff HEAD~3 -- path/to/file.ts`

## Step 5 — Fix

Apply the minimal fix:
- Make a surgical change — only what the bug requires
- Do **not** refactor surrounding code while fixing
- Update or add a test that would have caught this bug

## Step 6 — Confirm Fixed

Run the full test + type-check to confirm no regressions:
```bash
npx tsc --noEmit       # must pass
npm test               # must pass, no new failures
```

Reproduce the original failure case — confirm it no longer occurs.

## Step 7 — Summary

Report:
- **Root cause**: what was actually wrong (one sentence)
- **Fix applied**: file(s) changed and what changed
- **Test added/updated**: yes/no, test name
- **Commands run**: all commands and their results
