---
name: debug
description: "Slash command: debug a failing test, runtime error, or unexpected behaviour using the structured debug skill."
inclusion: manual
---

# /debug

Invoke the `debug` skill to systematically diagnose and fix a problem.

## Usage

- `/debug` — describe the error in the next message; agent will reproduce it first
- `/debug npm test` — run this command first to capture the failure, then debug
- `/debug src/services/cognitoService.ts` — focus debugging on this file

## What happens

Load and follow `.kiro/skills/debug/SKILL.md` in full:

1. **Reproduce** — run the failing command and capture exact output
2. **Isolate** — narrow to the specific file/function/data causing the failure
3. **Hypothesise** — state a theory before touching code
4. **Verify** — confirm the hypothesis without patching
5. **Fix** — apply the minimal surgical fix
6. **Confirm** — run `npx tsc --noEmit` + `npm test` to verify no regressions

Report root cause in one sentence at the end.
