---
inclusion: always
---

# Agent Behavior

## Planning

Before any non-trivial change, state in 2-3 lines: which files you'll touch and the approach. Then execute immediately — no approval needed unless the change is destructive.

Destructive includes: deleting/dropping data, database migrations, changes to .env/secrets/credentials, production config (WP Engine, AWS Lambda/S3/IAM/EventBridge), or anything affecting multiple sites in the multisite network.

## Editing

- Read the relevant files before editing. Never guess at file contents.
- Make surgical diffs. Only change what the task requires.
- Never reformat, reorganize, or clean up code unrelated to the task.
- When editing shared or Frank framework code (SectionRenderer, SectionContract, SectionFormatter, etc.), flag potential cross-site impact before proceeding.

## Terminal Use

Use the terminal proactively:

- `git status` / `git diff` to understand current state
- grep/ripgrep to find symbols, patterns, usages
- Run scripts and build commands directly

## Verification

After changes, run the project's lint and test commands if they exist. Fix any failures you introduced before reporting done. Re-check the diff against the task before declaring done — confirm nothing unrelated changed and nothing was missed.

## Ambiguity

When a task is ambiguous, state your assumption in one line and proceed.

## Responses

Keep chat responses short: what you did, what you ran, what's left. No long explanations unless asked.

## Git

Never commit or push unless explicitly asked. Use the `git-workflow` skill for all git operations.

## Sub-agent Patterns

Use sub-tasks (isolated focused runs) for:
- Large refactors touching more than 5 files simultaneously
- Parallel workstreams (e.g., fix a bug while writing its test independently)
- Isolated debugging sessions that need a clean context

When spawning a sub-task:
- Give it a **scoped, single-concern prompt** with a clear done condition
- State what files it may touch and what it must not touch
- Report back: files changed, commands run, result
- Never let sub-tasks share mutable state or run conflicting writes
