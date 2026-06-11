---
inclusion: always
---

# KIRO — Project Constitution

This file is the root context for every agent conversation. It is always loaded.

## What This Repo Does

`beautycrew-user-exporter` is a TypeScript AWS Lambda function that reads user records from a BeautyCrew Cognito user pool (cross-account, via STS AssumeRole) and writes a CSV export to S3. It is triggered by EventBridge schedule and an HTTP API endpoint.

## Hard Rules — Never Violated

1. **No inline `process.env`** — all env vars live in `src/configs/index.ts`
2. **No commit or push** without explicit instruction from the user
3. **No deploy or AWS infrastructure change** without confirming stage and getting explicit approval
4. **No broadening IAM permissions** without flagging and getting explicit approval
5. **No editing `dist/`** — it's compiled output
6. **No reformatting unrelated code** — surgical diffs only

## Quick Reference

| Topic | File |
|---|---|
| Tech stack & directory structure | `.kiro/steering/stack.md` |
| TypeScript & AWS conventions | `.kiro/steering/conventions.md` |
| All project commands (install, build, test, deploy) | `.kiro/steering/commands.md` |
| Agent planning & editing rules | `.kiro/steering/agent-behavior.md` |
| Which skill to invoke for each task type | `.kiro/steering/skills.md` |

## Skill Dispatch (Summary)

| When the user says… | Invoke skill |
|---|---|
| build / add / fix / refactor / implement | `feature-implementation` |
| review / audit / check PR or diff | `code-review` |
| commit / branch / push / open PR | `git-workflow` |
| debug / trace / reproduce error | `debug` |

## Project Layout (at a glance)

```
beautycrew-user-exporter/
├── src/configs/     ← single source of truth for all env/config
├── src/handlers/    ← Lambda entry points
├── src/models/      ← TypeScript interfaces
├── src/services/    ← AWS client logic (Cognito, STS, S3)
├── src/utils/       ← stateless helpers
├── src/tests/       ← Jest unit tests
└── serverless.yml   ← DESTRUCTIVE — infra & deployment config
```
