---
inclusion: always
---

# Commands — beautycrew-user-exporter

All commands run from `beautycrew-user-exporter/`.

## Install

```bash
npm install
```

## Build

```bash
npm run build          # tsc compile → dist/
npm run build:watch    # watch mode
```

## Test

```bash
npm test               # jest (all tests in src/tests/**/*.test.ts)
npm run test:watch     # watch mode
```

## Lint

No ESLint config present — TypeScript strict mode (`tsc --noEmit`) is the lint step:

```bash
npx tsc --noEmit       # type-check without emitting files
```

## Deploy

⚠️ Destructive — affects live AWS infrastructure. Confirm stage before running.

```bash
npm run deploy              # build + serverless deploy (dev stage)
npm run deploy:prod         # build + serverless deploy --stage prod
serverless remove           # tear down the stack
```

Requires env vars set (via `.env` or shell): `S3_BUCKET`, `COGNITO_USER_POOL_ID`, `COGNITO_CROSS_ACCOUNT_ROLE_ARN`

## Local Scripts (ts-node, not deployed)

```bash
npx ts-node scripts/runFullLoad.ts          # trigger full load locally
npx ts-node scripts/saveFullLoadLocally.ts  # save CSV to output/ locally
npx ts-node scripts/testS3Upload.ts         # test S3 upload connectivity
node scripts/debugFullLoad.js               # debug compiled version
```
