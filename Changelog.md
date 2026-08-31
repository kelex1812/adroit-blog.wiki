# adroit-blog — Changelog

Track of shipped functionality.

## 2026-08-31

**/reset-password no longer leaks the new-password form to guests** — The password-reset new-password page is gated server-side before rendering. Guests without a valid reset session are redirected to `/login?next=/reset-password`; expired/invalid reset links show a `role=alert` error message with a "Request a new link" action and zero password inputs. Closes the SSR leak where the raw new-password form HTML was served to any unauthenticated visitor (fix t_13982e68, PR #172).

## 2026-08-30

**Paywall panel Light-mode contrast fix** (2026-08-30) — Course-locked Paywall now renders as a dark navy panel with readable white text in Light mode (was white-on-light). Ships the .paywall-panel rule in globals.css reusing existing tokens, plus the follow-up accent-label contrast fix (4.88-5.75:1 AA).

