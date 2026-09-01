# adroit-blog — Changelog

Track of shipped functionality.

## 2026-09-01

**SSR /blog listing + client filter island** (B-08) — The `/blog` index is now a server-rendered listing with a thin client filter island. `src/app/blog/page.tsx` is a server component that resolves the `posts` dataset server-side and renders the first page (featured hero + 8 post cards + pagination) into the initial HTML, addressing Brainiac findings #3 (client-only shell hurting LCP/INP/CWV and under-rendering for partial-JS crawlers) and #9 (the ~48 KB `posts.ts` riding in the client JS bundle; it is now resolved on the server, not shipped as an executable client chunk). The interactive controls (category pills, All/Unread/Read filter, sort toggle, pagination) live in `src/components/BlogListing/BlogListingClient.tsx`, a `"use client"` island that hydrates on top of the server-rendered content and preserves the featured-post hero, read-progress bar, and guest sign-in prompt. Posts per page bumped 4 → 8. Verified live at https://adroit-blog-two.vercel.app/blog: HTTP 200 with the 8 post cards in the raw HTML, and the filter island mounts and reacts (clicking Unread toggles state, updates URL to `?read=unread`, re-renders the list). Zero console/network errors. All three audits PASS; 427 tests green.

## 2026-08-31

**Password-reset update route hardening: origin check + rate limit** (PR #174) — The password-reset update API route (`/api/auth/reset-password/update`) now has defense-in-depth hardening that was committed but never shipped. Two guards now run before any request body is parsed: (1) an origin check that rejects cross-origin requests with HTTP 403 (CSRF protection, CWE-352), and (2) a per-IP sliding-window rate limit (30 requests/min) that returns HTTP 429 (brute-force protection, CWE-307). This closes the gap where the hardening existed in code but was not live in production. Verified live: cross-origin POST returns 403, homepage returns 200. All three audits (a11y/lara, QA/zod, security/val-el) PASS; 384 tests green. Risk LOW (defense-in-depth on an auth-gated route, +77/-3 lines across 3 files).

**A11Y fix: focus indicators + hint-text contrast on auth forms** (v1.0) — The password-reset flow's auth forms (forgot-password, reset-password, login) now meet WCAG accessibility standards. Two a11y audit findings were fixed: (1) WCAG 2.4.7 Focus Visible (HIGH) - removed focus:outline-none from the five text inputs so keyboard focus shows a visible brand-red ring; and (2) WCAG 1.4.3 Contrast (MEDIUM) - raised hint text from text-gray-400 to text-gray-500 so helper text passes WCAG AA on white. Purely presentational Tailwind class edits; no auth logic, data, or API changes. All three audits (a11y/lara, QA/zod, security/val-el) PASS; 384 tests green.

**Password Reset flow shipped** — The Adroit Academy now has a full password-reset flow (build t_e25638b3): an enumeration-safe request route at `/forgot-password` (one-time link, valid 30 minutes), an authenticated `/api/auth/reset-password/update` route, a resend-confirmation route, and a Supabase recovery-code callback. The `/reset-password` page is a server component that gates before rendering: guests are redirected to `/login?next=/reset-password`, and `?error=expired` / `?error=invalid` render a `role=alert` state with zero password inputs.

**/reset-password no longer leaks the new-password form to guests** — The password-reset new-password page is gated server-side before rendering. Guests without a valid reset session are redirected to `/login?next=/reset-password`; expired/invalid reset links show a `role=alert` error message with a "Request a new link" action and zero password inputs. Closes the SSR leak where the raw new-password form HTML was served to any unauthenticated visitor (fix t_13982e68, PR #172).

## 2026-08-30

**Paywall panel Light-mode contrast fix** (2026-08-30) — Course-locked Paywall now renders as a dark navy panel with readable white text in Light mode (was white-on-light). Ships the .paywall-panel rule in globals.css reusing existing tokens, plus the follow-up accent-label contrast fix (4.88-5.75:1 AA).

