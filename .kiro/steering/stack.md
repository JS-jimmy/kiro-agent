---
inclusion: always
---

# Tech Stack — beautycrew-user-exporter

## Core

- **TypeScript 5.6** — strict mode, `ES2020` target, compiled to `dist/`
- **Node.js 20** — Lambda runtime (`nodejs20.x`)
- **AWS Lambda** — single function (`exportUsers`) triggered by EventBridge schedule + HTTP API
- **AWS Cognito** — source: BeautyCrew user pool in `am-digital-evergreen-prod` (cross-account via STS)
- **AWS S3** — destination: CSV exports to `am-bh-user-export-nonprod-*` bucket
- **AWS STS** — cross-account role assumption to read prod Cognito from nonprod Lambda

## Frameworks & Tools

- **Serverless Framework v3** — deploy, remove, stage management (`serverless.yml`)
- **ts-jest** — Jest preset for TypeScript tests
- **@aws-sdk v3** — `client-cognito-identity-provider`, `client-s3`, `client-sts`

## Directory Structure

```
beautycrew-user-exporter/
├── src/
│   ├── configs/        # Env-driven config object (single source of truth)
│   ├── handlers/       # Lambda entry points (exportUsers.ts)
│   ├── models/         # TypeScript interfaces (user.ts, ExportResult)
│   ├── services/       # Business logic (cognitoService, exportService)
│   ├── utils/          # Stateless helpers (csv.ts, s3.ts)
│   └── tests/          # Jest tests (*.test.ts)
├── scripts/            # One-off local runner scripts (ts-node, not deployed)
├── dist/               # Compiled output — never edit directly
├── serverless.yml      # Infra + deployment config — treat as destructive
├── tsconfig.json
└── package.json
```

## Where New Code Goes

| What | Where |
|---|---|
| New Lambda handler | `src/handlers/` + register in `serverless.yml` |
| New AWS service client | `src/services/` |
| New data shape / type | `src/models/` |
| Reusable helper (CSV, S3, etc.) | `src/utils/` |
| New env variable | `src/configs/index.ts` + `serverless.yml` env block |
| One-off local script | `scripts/` (ts-node, not deployed) |
