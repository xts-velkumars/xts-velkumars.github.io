# xts-velkumars.github.io

Source for [xts-velkumars.github.io](https://xts-velkumars.github.io), a technical blog on .NET, Azure and AI engineering.

Built with Jekyll and the Minima theme, published by GitHub Pages from the `main` branch.

## Write a post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-title-in-kebab-case.md` with this front matter:

```yaml
---
layout: post
title: "Post title"
description: "One or two sentences for search results and social cards."
date: 2026-12-15
tags: [dotnet, azure]
image: /assets/images/2026/cover.png
---
```

Images go in `assets/images/<year>/`. The post URL is `https://xts-velkumars.github.io/<title-in-kebab-case>/`; use it as the canonical URL when cross-posting.

## Preview locally

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
