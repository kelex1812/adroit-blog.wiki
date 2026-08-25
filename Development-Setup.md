# Development Setup

Prerequisites and local development for the Adroit Consulting site.

## Prerequisites

- **Node.js** — the project uses Next.js 16 / React 19.
- **npm** — package manager.
- **Supabase project** — `zrggxfdyptiahskogwnn`. The `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` env vars must be set.

## Install & Run

```bash
npm install          # install dependencies
npm run dev          # start the dev server (Next.js, default :3000)
```

For production-like behavior:

```bash
npm run build        # prebuild (generates data) + next build
npm start            # run the production build
```

## Environment Variables

The Supabase URL and anon key are required (server client throws if missing):

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

## Content Generation

The build regenerates the static data arrays:

```bash
npm run prebuild     # node scripts/build-posts.js && node scripts/build-learn.js
```

If you add or edit MDX content, run this (or `npm run build`) to regenerate `src/data/posts.ts` and `src/data/learn.ts`.

## Git Workflow

- The repo is `kelex1812/adroit-blog`, default branch `main`.
- Pushing to `main` triggers a Vercel auto-deploy.
- The `.gitignore` carries worker-scratch patterns (reports/, metadata JSON, one-off scripts) so only curated content/feature commits land.

## Common Gotchas

- **Never hand-edit `src/data/posts.ts` or `src/data/learn.ts`** — they're generated. Regenerate via `prebuild`.
- **The blog listing page is client-rendered** — grepping raw HTML for a slug returns 0 even when a post is live (slug appears only after hydration). Verify via the post URL (200) + `feed.xml` + git HEAD == origin/main.
- **Frontmatter must be stripped before MDX compile** — keep `src/lib/mdx.ts` `stripMDXFrontmatter()` and the blog + learn renderers in sync.
- **Note for AI agents:** read the Next.js version's docs in `node_modules/next/dist/docs/` before writing code — this version has breaking changes vs older Next.js.
