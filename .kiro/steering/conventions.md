---
inclusion: always
---

# Coding Conventions — beautycrew-user-exporter

## TypeScript

- `strict: true` — no implicit `any`, no non-null shortcuts without justification
- Prefer `interface` for data shapes (models), `type` for unions/aliases
- All env vars accessed via `src/configs/index.ts` — never `process.env` inline elsewhere
- Use `??` for env fallbacks, document why defaults exist
- Non-null assert (`!`) only after a null guard or where truly impossible; add a comment

## Functions & Modules

- One concern per file — services own AWS client interactions, utils are stateless helpers
- Export named functions, not default exports
- Async/await throughout — no `.then()` chains
- Log structured objects with `console.log('label', { key: value })` — no string concatenation
- Use `console.warn` for recoverable issues, `throw new Error(...)` for unrecoverable ones

## AWS / Lambda

- All AWS config comes from `src/configs/index.ts` — region, ARNs, bucket names
- IAM permissions defined in `serverless.yml` — never broaden them without review
- Lambda timeout is 900s (full Cognito page scan) — don't add blocking sleeps
- Cross-account Cognito access via STS `AssumeRole` — credentials are ephemeral, recreate client per invocation

## Naming

- `camelCase` for variables, functions, parameters
- `PascalCase` for interfaces, types, classes
- Files: `camelCase.ts` matching the primary export name
- Test files: `<unit>.test.ts` inside `src/tests/`

## S3 Key Conventions

- Full load: `BeautyCrewDatabase/full/full_load.csv`
- Incremental: `BeautyCrewDatabase/<YYYY-MM-DD>/incremental_<YYYY-MM-DD>.csv`
- Key prefix comes from `config.s3.keyPrefix` — never hardcode `BeautyCrewDatabase` outside config

## Tests

- Tests live in `src/tests/`, named `<subject>.test.ts`
- Mock AWS SDK clients in tests — never hit real AWS in unit tests
- `clearMocks: true` is set globally in jest config — no need for manual `mockReset`
