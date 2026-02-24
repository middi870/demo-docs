---
title: "Getting Started with This Blog Engine"
date: "2024-01-15"
author: "You"
tags: ["meta", "guide"]
description: "A walkthrough of how this static Markdown blog engine works, with tips for adding and managing posts."
---

This is a fully static Markdown blog engine. There is no backend, no database, and no build step. Every post is a `.md` file. Routing is handled by URL hash. All rendering happens in the browser.

## How It Works

The engine has three core parts:

1. **`index.html`** — The single-page application. Contains all layout, styles, and JavaScript logic.
2. **`posts.json`** — The post index. Drives the sidebar and enables search/filtering without fetching every file.
3. **`posts/*.md`** — Your actual content, written in Markdown with YAML frontmatter.

When a visitor loads the site, the SPA fetches `posts.json`, populates the sidebar, then reads the URL hash to determine which post (if any) to load. Navigating to `#my-post` causes the engine to fetch `posts/my-post.md`, parse its frontmatter, render the Markdown, and display it.

## Adding a New Post

**Step 1.** Create a Markdown file in the `posts/` directory:

```bash
touch posts/my-new-post.md
```

**Step 2.** Add frontmatter at the top:

```yaml
---
title: "My New Post"
date: "2024-02-01"
author: "Your Name"
tags: ["javascript", "tutorial"]
description: "A short description for search results."
---

Your content starts here...
```

**Step 3.** Register it in `posts.json`:

```json
{
  "posts": [
    {
      "slug": "my-new-post",
      "title": "My New Post",
      "date": "2024-02-01",
      "author": "Your Name",
      "description": "A short description for search results.",
      "tags": ["javascript", "tutorial"]
    }
  ]
}
```

That's it. No rebuild, no deploy pipeline, no compilation.

## Frontmatter Reference

| Field         | Type     | Required | Description                                 |
|---------------|----------|----------|---------------------------------------------|
| `title`       | string   | ✓        | Post title shown in header and sidebar      |
| `date`        | string   | ✓        | ISO date (`YYYY-MM-DD`) for sorting         |
| `author`      | string   |          | Displayed below the title                   |
| `tags`        | array    |          | Used for tag filtering in the sidebar       |
| `description` | string   |          | Used in search matching (not rendered)      |

## Customizing the Engine

Open `index.html` and find the `CONFIG` object near the top of the `<script>` block:

```js
const CONFIG = {
  postsIndex: './posts.json',  // path to your post index
  postsDir:   './posts/',      // directory where .md files live
  siteName:   'dev/notes',     // displayed in the logo and page title
};
```

Change `siteName` to rebrand the site. Change the paths if your file structure is different.

## Search and Filtering

Search works entirely in the browser — no server required. It matches against `title`, `description`, and `tags` from `posts.json`. The Markdown file is never fetched just to search it; the description field in `posts.json` is your search excerpt.

Tag chips appear automatically when your posts have tags. Clicking a tag filters the list. Search and tag filters compose: you can filter by tag *and* search simultaneously.

## What's Next

Future extensions you can build on top of this architecture:

- **RSS feed** — Generate a static `rss.xml` as part of your workflow (or write a tiny script that reads `posts.json`)
- **Reading progress bar** — A CSS-only or JS scroll listener on `#content`
- **Dark/light toggle** — Swap CSS variables on a data attribute on `<html>`
- **Pagination** — Slice `allPosts` in the sidebar render and add prev/next buttons
- **Comments** — Drop in [giscus](https://giscus.app) (GitHub Discussions-backed, fully static)
