# CI audit — ufo-token-landing

Last detected failure: test (20.x): The strategy configuration was canceled because "test._18_x" failed · test (18.x): npm cache is not found

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (TypeScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
