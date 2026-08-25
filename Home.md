# Adroit Consulting Site

The **Adroit Consulting site** — a Next.js application (App Router) hosting the Adroit Consulting blog and the Learn tab (learning paths and certification-prep courses). Published content is authored as MDX and generated into static data at build time; user accounts, progress, and quizzes are backed by Supabase.

**Production deployment:** `https://adroit-blog-two.vercel.app` (Vercel project `adroit-blog`; Vercel auto-deploys from `main`). The production domain `adroit.io/blog` is intentionally not wired until launch.

## Contents

- [Architecture](Architecture)
- [Content Pipeline](Content-Pipeline)
- [Learn Tab & Course Progression](Learn-Tab-and-Course-Progression)
- [Auth & User Progress](Auth-and-User-Progress)
- [Admin & Course Catalog](Admin-and-Course-Catalog)
- [Development Setup](Development-Setup)
- [Testing](Testing)

## Quick Facts

| | |
|---|---|
| **Framework** | Next.js 16 (App Router), React 19 |
| **Styling** | Tailwind CSS v4 with semantic design tokens |
| **Content** | MDX (blog + learn) → generated static data |
| **Backend** | Supabase (auth, progress, quizzes) |
| **Deployment** | Vercel (auto-deploy on push to `main`) |
| **Repo** | `kelex1812/adroit-blog` |
| **GitHub board** | "Adroit Consulting Site" Projects board |

## Key Scripts

```bash
npm run dev          # development server
npm run build        # prebuild + next build
npm run prebuild     # node scripts/build-posts.js && node scripts/build-learn.js
npm run lint         # eslint
npm test             # vitest run
```
