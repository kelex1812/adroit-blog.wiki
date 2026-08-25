# Learn Tab & Course Progression

The Learn tab hosts **learning paths** and **certification-prep courses**. Each series follows the **Course Progression Pattern** — a canonical model every course adopts.

## The Progression Model

Every course ships three quiz tiers plus a certificate, in a strict progression:

```
Lessons (with per-lesson quiz) → Knowledge Checks → Cert Prep Exam → Certificate
        3 questions each            15 questions      60 questions
                                    pass ≥80%         timed 105 min
                                                      pass ≥72%, locked until
                                                      all checks pass
```

| Tier | Where | Pass rule |
|---|---|---|
| **Lesson quiz** | On each lesson page | None — practice |
| **Knowledge check** | `/learn/<series>/check/<n>` | Best score ≥80% |
| **Cert prep exam** | `/learn/<series>/exam` | ≥72%, timed, unlimited retakes, locked until all checks ≥80% |
| **Certificate** | `/learn/<series>/certificate` | All lessons + exam ≥72% |

## Auth Gating

- **Quizzes are hidden entirely for guests.** No question text reaches the HTML for logged-out users.
- Guests see a sign-up CTA placeholder on lesson pages; authed users see the interactive quiz.
- All grading is **server-side** (client answers are hints only; correctness recomputed from canonical question JSON).

## Series Grouping

Series are grouped on the Learn hub via the `group` field in `series.json`:

- **Certification tracks** → "Salesforce Certifications" group
- **General learning paths** → "Learning Paths" group (default)

`group` lives in `series.json` and is regenerated into `src/data/learn.ts` by `build-learn.js`. Never hand-edit `learn.ts`.

## Current Series

| Series | Type |
|---|---|
| `salesforce-architect` | Learning path (Salesforce System Architect Primer) |
| `agentic-ai` | Learning path (Agentic AI Implementation) |
| `ai-at-work` | Learning path (AI at Work company training) |
| `omni-studio-cert` | Certification (OmniStudio Developer) |
| `hermes-consultant` | Learning path (Hermes Agent Consultant) — pending launch |

## Course Status (course catalog)

Courses have a lifecycle controlled by the admin:

| Status | Who sees it | Content access |
|---|---|---|
| `pending` | Admins only | Admins only (not yet launched) |
| `live` | All users | Gated by entitlement (purchase/subscription/grant) |
| `archived` | Admins only | Retired |

Course status + entitlements live in the **database** (`courses`, `user_entitlements` tables), not in content files. See [Admin & Course Catalog](Admin-and-Course-Catalog).

## Adding a New Series

1. Drop a folder `content/learn/<series>/` with a `series.json`.
2. Author lesson MDX files with the canonical frontmatter contract.
3. Regenerate `learn.ts` via `node scripts/build-learn.js`.
4. Add a `seriesShortLabel` entry in `src/lib/learn.ts`.
5. Set the series status in the database (pending → live when ready).
