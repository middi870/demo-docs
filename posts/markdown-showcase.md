---
title: "Markdown Feature Showcase"
date: "2024-01-10"
author: "You"
tags: ["markdown", "demo"]
description: "Demonstrating all supported Markdown features: code blocks, tables, blockquotes, and more."
---

This post exists to demonstrate every Markdown feature the engine supports. Use it as a reference or a visual regression check when customizing styles.

## Typography

Normal paragraph text is rendered in **Lora**, a refined serif typeface suited for long-form reading. **Bold text** uses a heavier weight. *Italic text* slants slightly. You can combine both: ***bold italic***.

Inline `code` is rendered in `Geist Mono` with a subtle background and a warm amber tint to distinguish it from prose.

## Headings

# h1 — Page Title Level
## h2 — Section Level
### h3 — Subsection Level
#### h4 — Minor heading

---

## Code Blocks

The engine wraps every fenced code block in a custom header with a language label and one-click copy button.

```javascript
// Hash-based router
function handleRoute() {
  const slug = window.location.hash.slice(1);
  if (slug) {
    loadPost(slug);
  } else {
    showHome();
  }
}

window.addEventListener('hashchange', handleRoute);
```

```python
def parse_frontmatter(text: str) -> tuple[dict, str]:
    """Extract YAML frontmatter from a Markdown string."""
    import re
    match = re.match(r'^---\s*\n(.*?)\n---\s*\n(.*)', text, re.DOTALL)
    if not match:
        return {}, text
    meta_raw, body = match.groups()
    meta = {}
    for line in meta_raw.splitlines():
        if ':' in line:
            key, _, val = line.partition(':')
            meta[key.strip()] = val.strip().strip('"\'')
    return meta, body
```

```bash
# Deploy to GitHub Pages
git add .
git commit -m "add new post"
git push origin main
```

```json
{
  "posts": [
    {
      "slug": "hello-world",
      "title": "Hello, World!",
      "date": "2024-01-01",
      "tags": ["first"]
    }
  ]
}
```

---

## Blockquotes

> The best static site is the one that doesn't need a server.

> Multi-line blockquotes work too. Just keep using the `>` prefix on each line.
> This makes it easy to write extended pull quotes or highlight key ideas.

---

## Lists

**Unordered:**

- Fully static — no server, no database, no build step
- Hash-based routing — works with GitHub Pages without 404 workarounds
- Frontmatter parsing — built-in, no external library needed
- Mobile responsive — sidebar slides in on small screens

**Ordered:**

1. Create a `.md` file in `/posts`
2. Add frontmatter at the top
3. Register the slug in `posts.json`
4. Push to GitHub — done

**Nested:**

- Architecture
  - `index.html` — SPA shell
  - `posts.json` — post index
  - `posts/*.md` — content files
- Features
  - Search
  - Tag filtering
  - Code highlighting

---

## Tables

| Library       | Purpose              | Size      | CDN Available |
|---------------|----------------------|-----------|---------------|
| marked.js     | Markdown → HTML      | ~45 KB    | ✓             |
| highlight.js  | Syntax highlighting  | ~30 KB    | ✓             |
| Google Fonts  | Typography           | ~10 KB    | ✓             |

---

## Links and Images

Links open inline: [GitHub Pages documentation](https://docs.github.com/en/pages).

Images render with rounded corners and a subtle border:

![Placeholder image](https://placehold.co/720x360/0d0d0d/19c37d?text=Blog+Image)

---

## Horizontal Rule

Use `---` to insert a divider:

---

That's all the standard Markdown features. The renderer is [marked.js](https://marked.js.org) with GFM enabled, so GitHub-flavored Markdown (tables, task lists, strikethrough) all work out of the box.
