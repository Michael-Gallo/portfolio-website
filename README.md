# Portfolio Website

Static site for [michaelgallo.dev](https://michaelgallo.dev), built with [Hugo](https://gohugo.io) and deployed on Cloudflare Pages.

## Development

```sh
hugo server
```

Site is at `http://localhost:1313`.

## Build

```sh
hugo --minify --gc
```

Output goes to `public/`. Run `bin/smoke` to build and verify key pages.

## Styles and Scripts

CSS and JavaScript live in `assets/` and are minified and fingerprinted at build time, so `static/_headers` can cache `/css/*` and `/scripts/*` as immutable. The Content Security Policy in `static/_headers` allows only same-origin scripts and styles, so avoid inline `style` attributes and inline scripts.

## Blog Posts

Create a post:

```sh
hugo new blog/my-post.md
```

Each post needs frontmatter:

```md
---
title: Example Post
date: 2026-06-08
description: A short summary for listings and metadata.
tags:
  - Go
---
```

The filename is used as the URL slug unless a `slug` field is provided.

### Images

Blog images live in `static/blog-images/<post-slug>/` and are served at `/blog-images/<post-slug>/...`:

```md
![Alt text](/blog-images/my-post/screenshot.png)
```

## Deployment (Cloudflare Pages)

Connect this repo to Cloudflare Pages with:

- **Build command:** `hugo --minify --gc`
- **Output directory:** `public`
- **Environment variable:** `HUGO_VERSION = 0.172.2`
- **Branch:** `master`
