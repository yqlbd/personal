# zhaoyiqing.com

Personal static site for Zhao Yiqing, built with Astro. It ships as plain HTML and
CSS with no client-side JavaScript.

## Commands

| Command | Action |
| --- | --- |
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start the local server at `http://localhost:4321` |
| `pnpm build` | Build the production site into `dist/` |
| `pnpm preview` | Preview the production build locally |

## Add a note

Create a Markdown file in `src/content/blog`, for example
`src/content/blog/my-first-note.md`:

```md
---
title: My first note
description: A short summary shown on the notes index.
published: 2026-07-05
draft: false
---

Write the note here.
```

The note will appear at `/notes/my-first-note/` after the next build. Set
`draft: true` to keep it out of the generated site.

## Cloudflare Pages

- Production branch: `main`
- Build command: `pnpm build`
- Build output directory: `dist`
- Root directory: `/` (repository root)
- Node version: `22` or newer

After connecting the GitHub repository in Cloudflare, add
`www.zhaoyiqing.com` under **Workers & Pages → project → Custom domains**.
