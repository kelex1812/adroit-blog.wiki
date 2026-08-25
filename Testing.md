# Testing

The site uses **Vitest** with React Testing Library.

## Running Tests

```bash
npm test             # vitest run (once)
npm run test:watch   # watch mode
```

## Test Locations

Tests live alongside their code as `*.test.ts` / `*.test.tsx` files:

- `src/lib/learn.test.ts` — Learn data helpers (ordering, progress)
- `src/lib/quiz.test.ts` — quiz logic
- `src/lib/api-security.test.ts` — CSRF origin allowlist
- `src/lib/certificate.test.ts` — certificate eligibility
- `src/app/api/profile/route.test.ts` — profile API
- `src/app/api/progress/quiz/route.test.ts`, `batch/`, `run/` — quiz APIs
- `src/app/api/continue-learning/route.test.ts`
- `src/lib/preview-auth.test.ts`
- `src/components/AvatarMenu.test.tsx`
- Various `src/lib/*.test.ts` (avatar, lesson-sort, redirect, sort)

## What's Tested

- **Learn data:** lesson ordering (number asc), progress derivation, series helpers.
- **Auth/security:** session resolution, CSRF origin checks, preview auth.
- **APIs:** profile, quiz attempts (lesson / batch / run), continue-learning.
- **Components:** key UI behaviors (avatar menu).
- **Access control** (as the catalog matures): `src/lib/access.ts` allowlist logic + route notFound gates.

## Note on Stale Test Counts

Because `learn.ts` is generated, tests that hardcode lesson counts can go stale after a new lesson lands. When that happens:

1. `node scripts/build-learn.js` — regenerate.
2. `npm test` — let stale expectations surface.
3. Update expectations.
4. Commit the regenerated `learn.ts` + tests together.
