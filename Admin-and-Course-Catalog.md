# Admin & Course Catalog

The admin backend manages the **course catalog** — course lifecycle, user roles, and entitlements. It powers the "courses unlock when purchased/subscribed" model.

## Course Statuses

Courses live in the `courses` table with a status:

| Status | Who sees the card | Content access |
|---|---|---|
| `pending` | Admins only | Admins only (preview via server-side MDX read) |
| `live` | All users | Gated by entitlement |
| `archived` | Admins only | Retired, hidden |

**Pending courses** are not in the sitemap, not statically generated, and not in JSON-LD. Admin preview reads the MDX server-side. Content lands in `pending` state when authored (the Daily Planet writes lessons with `status: draft`, which the generator skips).

## Access Models

| Model | Entitled when |
|---|---|
| `free` | Any signed-in user |
| `subscription` | User has an active subscription |
| `one-time` | User purchased this course |
| `sub-or-one-time` | Subscription OR one-time purchase |
| `granted` | Admin assigned the course to the user (with grant note) |

## How a User Gets Access

1. **Admin grant** — Admin panel → Users → grant course → writes a `user_entitlements` row (`source = granted`) → user immediately entitled.
2. **One-time purchase** (later) — payment webhook writes `user_entitlements` (`source = one-time`).
3. **Subscription** (later) — active `subscriptions` row grants access to subscription-tier courses.
4. **Free course** — any signed-in user passes automatically.
5. **Launch** — admin flips a course `pending → live`; catalog + syllabus go public, content still waits for the entitlement check.

## The Source of Truth

**Course status + entitlements live in the database, NOT in content files.** Content (MDX) is authored independently by the Daily Planet; the database controls visibility and access. This separation lets content and platform teams work without crossing streams.

## Admin Features

- **Course management:** list all courses + status; set status; set access model + price; launch; admin preview of pending content.
- **User management:** list users (name, email, role, entitlements); assign admin/member; grant/revoke course entitlements (with grant note); bulk grant.
- **User-course matrix:** see per-user what courses they have.
- **Audit log:** `admin_audit_log` records who launched/granted/revoked/changed role, when.

## Security

- **Every `/admin` route + API is role-gated server-side** — a non-admin typing `/admin` gets 404/403, not a dashboard.
- RLS on all tables; owner can't read another's entitlements; non-admin can't write.
- Entitlement check on every progress/quiz API.

## Payments

Payment integration (Stripe/webhook) is a **later hookup**. The model is built so a payment webhook just writes `user_entitlements` / `subscriptions` rows; the access logic needs no changes. Until then, access is grant-driven via the admin panel.
