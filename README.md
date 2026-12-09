# CSAIR Blog

Jekyll + GitHub Pages blog for **CSAIR (Computer Systems and Artificial Intelligence Research)** at IBA, served at `https://csair-iba.github.io/blogs/`.

## Local preview

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
```

Then open [http://127.0.0.1:4000/blogs/](http://127.0.0.1:4000/blogs/).

## Writing a post

1. Add a Markdown file in `_posts/` named `YYYY-MM-DD-your-slug.md`:

```yaml
---
layout: post
title: "Your Post Title"
date: "2026-12-09"
author: syed-taha
category: "Operating Systems"
excerpt: "One or two sentences summarizing the post."
math: false
---

* TOC
{:toc}

Your post content here.
```

2. Place images in `images/` and reference them as `/blogs/images/your-image.webp`.
3. Set `math: true` in frontmatter if your post uses KaTeX (`$...$` or `$$...$$`).
4. Add yourself to `_data/authors.yml` if you are a new author (or write your full name directly in `author:`).
5. Push or open a pull request to `main`. GitHub Pages builds and deploys automatically.

<!-- 
## Enabling Giscus comments

1. Enable **Discussions** in `csair-iba/blogs` (`Settings > General > Features > Discussions`).
2. Install the [giscus GitHub app](https://github.com/apps/giscus) on `csair-iba/blogs`.
3. Go to [giscus.app](https://giscus.app), enter `csair-iba/blogs`, select the `Announcements` category, and copy the `data-category-id`.
4. Paste it into `giscus.category_id` in `_config.yml`. 
-->
