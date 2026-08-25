# Content Pipeline

The site has two content paths: the **blog** (public articles) and the **Learn tab** (learning lessons). Both are authored as MDX and generated into static data at build time.

## Blog Articles

Articles are written as MDX into `content/blog/<slug>.mdx`. The publishing flow:

```
research → write MDX (1200+ prose words, GFM endnote citations)
→ node scripts/build-posts.js (regenerates src/data/posts.ts)
→ git add/commit/push → Vercel auto-deploys
```

**Blog articles remain public.** The blog's draft → published flow is separate from the Learn tab's gating.

### Frontmatter contract (blog)

```yaml
---
title: "Title"
slug: kebab-case-slug
excerpt: "One-sentence card summary."
category: "Salesforce" | "React & Web Dev" | "AI & Consulting" | "Marketing" | "UI/UX" | "Project Management"
categoryColor: sf | react | ai | mkt | ux | pm
categoryGradient: "from-sky to-sky-dark" | ...
date: "Month DD, YYYY"
author: "Adroit Consulting"
authorInitials: "AC"
readTime: "N min read"
tags: [Tag1, Tag2]
bannerImage: "/banners/<slug>.png"
---
```

Every article requires a real banner image at `public/banners/<slug>.png`.

## Learn Lessons

Lessons are written into `content/learn/<series>/<slug>.mdx` with a canonical learning frontmatter contract: `title, slug, series, lesson, excerpt, date, author, readTime, tags`.

- Lessons sort by **lesson number ascending** (not date).
- **Draft lessons** (`status: draft`) are excluded from the public build — used to author content that stays admin-only/pending until launched.
- A `series.json` in each series dir configures the series name, description, and gradient.

## Writing Standards

- **No em-dashes** anywhere (Chris's hard rule; the #1 AI tell).
- **No AI-slop tells** (clichés like "The bottom line", "dive into", rule-of-three stacking).
- **Citations use GFM endnotes** (`[^n]` markers + numbered `[^n]:` definitions). The renderer auto-generates the Sources section. No inline `[Source: url]` markers.
- Blog articles must be **1200+ prose words** (no upper limit). Lessons have no word cap.
- Mechanical gate: `python3 ~/.hermes/scripts/verify-article.py` (blog) and `python3 ~/.hermes/scripts/verify-lessons.py` (learn) must exit 0 before commit.

## Editorial Review

All content written for people to read gets reviewed by Perry (editor). Blog articles are reviewed pre-publish; Learn lessons are reviewed post-publish with a fix loop. See the Fortress editorial conventions.
