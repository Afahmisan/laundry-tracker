# FAFE Laundry Tracker: agent context

Read this before any change. `docs/` is the source of truth: if code and docs disagree, update the doc first and tell the team.

## What this is
A laundry management app for a real shop (FAFE Laundry, owned by the PM's parents), built as the Pemrograman Web final project at ITS. Demo on localhost **Monday 14 Dec 2026, 13:00**, then deployed for real use.

- Staff (low tech literacy, phones only) record notas, move them through the washing stages, hand them over.
- Owner manages services and prices, settles monthly bills, watches the dashboard.
- Customers open a tracking link (`/t/:token`) sent over WhatsApp to see their nota and its status.

## Repos
| Folder | Repo | Stack |
|---|---|---|
| `backend/` | laundry-tracker-backend | Express 5, Prisma 6, PostgreSQL (Neon), JavaScript ESM, zod |
| `frontend/` | laundry-tracker-frontend | React 19, React Router, Tailwind 4, Vite, Fetch API |
| `docs/` | this repo | Phase 1 to 5 documents |

Mandatory stack from the brief: do not replace React, React Router, Tailwind, Express, PostgreSQL, Prisma or Fetch API. No TypeScript, no extra UI kit, no axios.

## Read first, by task
- Business rules (BR-xx), requirements (FR-xx), stories: `docs/02-product-requirements.md`
- Status flow, allowed actions per status, error cases: `docs/03-business-process.md`
- Schema, API contract, transactions, auth, error format: `docs/04-system-design.md`
- Issues, owners, schedule, Definition of Done: `docs/05-development-plan.md`

## Rules that must hold
- Status flow lives only in `backend/src/domain/order-flow.js`. The route depends on the nota's services (`needsWash`, `needsIron`); the end branches to DIAMBIL or DIANTAR.
- The frontend never recomputes business rules. It shows buttons from `allowedActions` in the API response.
- Every status-dependent update is compare-and-set: `updateMany({ where: { id, status: expected } })`, check `count`, else 409.
- Multi-record actions (create nota, handover + pay, monthly settlement) run in `prisma.$transaction` and write `OrderLog` inside it.
- Money is integer rupiah. Totals are computed on the server from stored prices, never taken from the client.
- Error responses are always `{ error: { code, message, fields? } }`: throw helpers from `backend/src/lib/errors.js`, validate input with zod via `middleware/validate.js`.
- Authorization is enforced in the backend (`requireAuth`, `requireRole('OWNER')`); hiding a button is not security.
- The public tracking endpoint never returns address, phone number or logs.

## Frontend conventions
- Call the API with `api()` from `src/api/client.js` and `useFetch`/`usePolling` from `src/hooks/`.
- Every data view has loading, empty and error states (`Loading`, `EmptyState`, `ErrorAlert`, `FieldError`).
- Use the existing classes (`key`, `key-primary`, `key-quiet`, `panel`, `field`, `field-label`) and tokens in `src/tokens.css`. No raw colours or fonts.
- Mobile first: tap targets at least 44px, text at least 16px, plain Indonesian copy, no em dash.
- UI text is Indonesian; code identifiers are English.

## Commands
```
backend:  npm run dev | npm test | npm run db:deploy | npm run db:seed
frontend: npm run dev   (proxies /api to localhost:3000)
```
Only the PM runs `prisma migrate dev`. Others run `npm run db:deploy` after pulling.

## Git
- One issue, one branch (`feat/12-form-nota`), PR to `main`, PM reviews.
- Commit under your own GitHub name; contribution is graded per person.
- Never commit `.env` or a connection string. Do not add AI co-author lines to commits.
