---
inclusion: always
---

# Agent Skills

When the task matches one of the following, load and follow the corresponding skill before responding.

| Task type | Skill to apply |
|---|---|
| Build, add, fix, refactor, implement anything in code | `feature-implementation` |
| Review code, audit a diff, check a PR | `code-review` |
| Commit, branch, push, open a PR | `git-workflow` |
| Debug, trace, reproduce error, failing test | `debug` |

Skills are located in:
- Workspace: `.kiro/skills/<name>/SKILL.md`
- Global: `~/.kiro/skills/<name>/SKILL.md`

## Slash Commands (manual steering files)

These appear in Kiro's slash command menu (`inclusion: manual`):

| Command | What it does |
|---|---|
| `/review` | Code review on current diff or specified file |
| `/commit` | Stage + commit with conventional commits |
| `/debug` | Structured debug session |
| `/check` | Type-check + test health gate |
| `/ship` | Full quality gate → review → commit → deploy gate |
