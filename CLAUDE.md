# sms-common-constants — notes

Shared enums, API codes, filters and the UI content dictionary (`src/content/{en,hi,gu}.ts`, served by sms-company
`GET /api/v1/content/dictionary`).

**Build warning:** `npm run build` runs `prebuild` = `rm -rf dist` first. On Windows there is no local `tsc`, so the
build deletes `dist/` and then fails — every service that symlinks this package then cannot start. Build inside a
container instead: `docker exec -w /app/sms-common-constants sms-company /app/node_modules/.bin/tsc -p tsconfig.json`.

## 2026-09-30
- `web.onboarding` (plan & payment + approval labels) added in en + hi for the school onboarding flow
  (docs/flows/school-onboarding). dist rebuilt in the sms-company container.

2026-10-19: content en/hi `web.fees` — fee reminder + delete-invoice keys (remindButton, remindConfirm, remindDone, remindFailed, remindDaily, deleteInvoice, deleteConfirm, deleted, deleteFailed).

## 2026-12-06 — web.feeMgmt (branch feat/2026-12-06-fee-management, LOCAL)
en + hi strings for the school Fee Management hub (sms-web). Build: no local typescript on Windows — build inside a
container that mounts this folder: `docker exec sms-school sh -c 'cd /sms-common-constants && /app/node_modules/.bin/tsc -p tsconfig.json'`,
then `docker restart sms-company` (serves /content/dictionary).

## 2026-12-24 — Queries & Suggestions (branch feat/2026-12-24-suggestions, NOT committed or pushed)
`content/en.ts` + `hi.ts`: `web.suggestions` (web page texts). The apps keep their own strings.

## 2026-12-25 — Help Center strings (branch feat/2026-12-25-help; PR to dev, 2026-12-25)
`web.helpCenter` added to `src/content/en.ts` and `hi.ts`. Merge before the next sms-company image build so the dictionary serves it.
