# Testing and Release Plan

## Declared commands
```bash
npm ci
npm run dev
npm run lint
npm run build
```

No test script is declared in the inspected root manifest. Commands have not been executed in this review.

## Required checks
- Route rendering, responsive layouts and keyboard accessibility.
- Authentication and session refresh.
- RLS and cross-user isolation with separate accounts.
- Moderator-only actions and audit logging.
- Resource submission, review, publication, reporting and deletion.
- Input validation, abuse/rate limits and file/link safety.
- Production smoke test and rollback procedure.

Record commit SHA, Node version, CI run URL and results before marking a release verified.
