# d3aux-io

Personal site built with [Astro](https://astro.build), deployed to GitHub Pages at
https://d3aux.github.io/d3aux-io/.

## Develop

```sh
npm install
npm run dev      # http://localhost:4321/d3aux-io/
npm run build    # outputs to dist/
npm run preview  # serve the built site
```

## Write a post

Add a Markdown file to `src/content/blog/`:

```md
---
title: My post
description: Optional summary
pubDate: 2026-12-11
draft: false
---

Post body.
```

Set `draft: true` to keep a post out of the build.

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`. One-time setup: in the repo's
Settings → Pages, set Source to "GitHub Actions".
