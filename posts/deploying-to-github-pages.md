---
title: "Deploying to GitHub Pages"
date: "2024-01-05"
author: "You"
tags: ["devops", "guide"]
description: "Step-by-step guide to deploying this blog to GitHub Pages — no CI/CD required."
---

GitHub Pages serves static files directly from a repository. Since this blog engine is entirely static — no build step, no SSR, no compilation — deployment is as simple as a `git push`.

## Prerequisites

- A GitHub account
- Git installed locally
- This blog engine's files on your machine

## Step 1: Create a Repository

Go to [github.com/new](https://github.com/new) and create a new repository.

For a personal or organization site, name it `<username>.github.io`. This makes the blog available at `https://<username>.github.io`.

For a project site, any repo name works. The blog will be at `https://<username>.github.io/<repo-name>`.

> If you use a project site (not `<username>.github.io`), update the asset paths in `index.html` if you use any absolute paths. All the paths in this engine are relative, so it works without changes.

## Step 2: Push Your Files

```bash
# Initialize if you haven't already
git init
git remote add origin https://github.com/<username>/<repo-name>.git

# Stage everything
git add .
git commit -m "initial commit: blog engine"

# Push
git push -u origin main
```

Your file structure should look like this:

```
/
├── index.html
├── posts.json
└── posts/
    ├── getting-started.md
    ├── markdown-showcase.md
    └── deploying-to-github-pages.md
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (in the left sidebar)
3. Under **Source**, choose **Deploy from a branch**
4. Select branch: `main`, folder: `/ (root)`
5. Click **Save**

GitHub will build and deploy within a minute. You'll see a green banner with your live URL.

## Step 4: Visit Your Blog

Navigate to `https://<username>.github.io` (or the project URL). You should see your blog running.

Test hash-based routing by clicking a post in the sidebar. The URL should update to `https://<username>.github.io#getting-started` and the post should load without a page refresh.

## Adding Posts After Deployment

Every time you add a post:

```bash
# 1. Create the .md file
echo "---
title: My New Post
date: $(date +%Y-%m-%d)
tags: []
---

Content here." > posts/my-new-post.md

# 2. Register in posts.json (edit manually)

# 3. Commit and push
git add posts/my-new-post.md posts.json
git commit -m "post: my new post"
git push
```

GitHub Pages redeploys automatically on every push to `main`. There is no build queue — the files you push are the files served.

## Custom Domain (Optional)

To use a custom domain like `blog.yourdomain.com`:

**1.** Add a `CNAME` file to the root of your repository:

```
blog.yourdomain.com
```

**2.** In your DNS provider, add a CNAME record:

| Type  | Name | Value                          |
|-------|------|--------------------------------|
| CNAME | blog | `<username>.github.io`         |

**3.** In GitHub Pages settings, enter your custom domain and enable **Enforce HTTPS**.

DNS propagation takes a few minutes to a few hours. After that, your blog will be live at your custom domain with a free TLS certificate from GitHub.

## That's It

No CI/CD pipeline. No Docker. No Lambda. No build minutes. Just files on a CDN, served globally, for free. That's the beauty of a fully static site.
