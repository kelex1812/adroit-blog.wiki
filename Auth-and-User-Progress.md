# Auth & User Progress

User accounts, session state, and progress tracking are handled by **Supabase**, accessed exclusively through server-side routes.

## Authentication

- Supabase project: `zrggxfdyptiahskogwnn`
- The server owns an **HttpOnly session cookie** (set by `/api/auth/login`, refreshed by the SSR client).
- The browser never talks to Supabase directly for session state — it reads `/api/auth/session` which resolves the cookie server-side.
- Why not `supabase.auth.getSession()` in the browser? The API routes authenticate from the HttpOnly cookie; a localStorage-only client session would be invisible to them.

## Password Reset

- `/forgot-password` requests a recovery code (enumeration-safe); `/api/auth/reset-password/update` sets a new password from a valid session; a resend-confirmation route and a Supabase recovery-code callback round out the flow.
- `/reset-password` is a **server component that gates before rendering**: guests without a valid reset session are redirected to `/login?next=/reset-password`, and `?error=expired` / `?error=invalid` render a `role=alert` state with no password inputs. This prevents the new-password form from leaking to unauthenticated visitors over SSR (fix t_13982e68, PR #172).

## Data Model

| Table | Purpose |
|---|---|
| `read_progress` | Which blog posts / lessons a user has read |
| `lesson_completion` | Which lessons a user has completed |
| `quiz_attempt` | Individual quiz answer attempts (per-user RLS) |
| `user_profiles` | Display name, username, theme preference |

All tables use UUID primary keys, an indexed `user_id` FK, **Row Level Security** (users can only access their own rows), and per-table CRUD policies.

## Course Catalog Tables

These back the course catalog + admin platform (see [Admin & Course Catalog](Admin-and-Course-Catalog)):

| Table | Purpose |
|---|---|
| `user_roles` | Admin / member role assignment |
| `courses` | Course status, access model, price |
| `user_entitlements` | Per-user course grants (subscription / one-time / granted) |
| `subscriptions` | Subscription state (display-only until payments hookup) |
| `admin_audit_log` | Audit trail of admin actions |

## Progress Derivation

- Published = lessons present in the series; total = highest lesson number (not hardcoded).
- Best quiz score = MAX over the user's completed runs (derived; no extra table).
- Progress rollup on the series page: lessons X/N · checks X/Y · exam best % · certification readiness bar.

## Client Hooks

- `useAuth` — reads `/api/auth/session`, refreshes on auth-changed event.
- `useLessonProgress`, `useReadProgress`, `useQuizProgress`, `useProgressSummary` — per-surface progress.
