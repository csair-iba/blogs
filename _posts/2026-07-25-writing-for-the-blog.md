---
layout: post
math: true
title: "Writing for the Blog"
date: "2026-07-25"
author: syed-taha
category: "Announcements"
tags: ["Announcements"]
excerpt: "How to fork, write, preview, and submit a post, plus a full reference for the Markdown this blog renders, including math."
---

* TOC
{:toc}
If you've got something worth writing about, here's the whole path: how the post you're reading right now got published, how to write and preview your own, and a reference for everything you can put in it.

## How posts get here

There's no login, no dashboard, no "new post" button on this site. Every post you read here is a Markdown file built by Jekyll and published through GitHub Pages. The source lives at [github.com/csair-iba/blogs](https://github.com/csair-iba/blogs), and every post arrives as a pull request against `main`.

### 1. Fork the repository

Go to [github.com/csair-iba/blogs](https://github.com/csair-iba/blogs) and fork the repository. Writers work from a fork rather than pushing directly to `main`, which lets anyone contribute without needing push access and keeps the main repo's branch list clean.

```bash
git clone git@github.com:your-username/blogs.git
cd blogs
```

### 2. Add your post

Create a new file in `_posts/` named `YYYY-MM-DD-your-post-slug.md`. The slug after the date becomes the post's URL, so keep it lowercase and hyphen separated. For example, `_posts/2026-11-04-optimizing-cache-coherency.md` publishes at `/blogs/optimizing-cache-coherency/`.

Every post starts with a frontmatter block: a fenced section of `key: value` pairs between two `---` lines at the top of the file. Here's a complete one:

```yaml
---
layout: post
title: "Your Post Title"
date: "2026-11-04"
author: your-author-slug
coAuthors: ["co-author-slug"]
category: "Operating Systems"
tags: ["Linux", "Scheduling"]
excerpt: "One or two sentences, around 160 characters. Shown on the blog index and as the page's meta description."
math: false
---
```

What each field does:

- **layout**: always `post`.
- **title**: the post's headline, shown at the top of the page and in the browser tab.
- **date**: `YYYY-MM-DD`. Used to sort the blog index newest first and shown in the post byline.
- **author**: your author slug from `_data/authors.yml` (or your full name if you aren't listed yet). If you're a regular contributor, add your entry to `_data/authors.yml` in the same PR.
- **coAuthors**: optional. A list of author slugs (or full names) for everyone else who wrote the post, for example `["author-one", "author-two"]`. All authors appear in the byline at the top of the post.
- **category**: the single primary topic, shown in the post header and on the blog index. Use one of the categories already in use rather than inventing a new one for a single post; skim a couple of existing posts to see what's there.
- **tags**: optional. A short list of more specific keywords.
- **excerpt**: a one- or two-sentence summary shown on the blog index and used as the page's meta description. Write it as an actual summary, not a placeholder.
- **math**: optional, defaults to `false`. Set `math: true` if your post includes LaTeX math (rendered with KaTeX).
- **published**: optional, defaults to `true`. Set `published: false` (or keep the file in `_drafts/`) if you want to keep a work in progress out of the live build.

Right after the closing `---`, add a table of contents marker if your post is long enough to benefit from the left-hand **Contents** sidebar:

```markdown
* TOC
{:toc}
```

Then write your post body in plain Markdown. Raw HTML is also supported when needed, but Markdown should be your default.

> Make sure you read `README.md` and `CONTRIBUTING.md` before writing.

### 3. Preview locally

Because this is a standard Jekyll site, you can check formatting, diagrams, math, and light/dark themes locally before opening a PR:

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
```

Then open [http://127.0.0.1:4000/blogs/](http://127.0.0.1:4000/blogs/) in your browser. If you're working on an unpublished draft in `_drafts/`, pass `--drafts` to `jekyll serve`.

### 4. Commit, push, and open a pull request

```bash
git add _posts/2026-11-04-your-post-slug.md
git commit -m "Add post: Your Post Title"
git push
```

If your post includes images, commit them alongside the post:

```bash
git add _posts/2026-11-04-your-post-slug.md images/your-image.webp
git commit -m "Add post: Your Post Title"
git push
```

Open a pull request from your fork targeting `csair-iba/blogs`'s `main` branch. A maintainer will review the writing for technical accuracy, clarity, and attribution. Small wording fixes can happen directly on the PR; once it's approved and merged, GitHub Pages builds and publishes the post automatically.

## Style reference

Everything below is real Markdown, rendered exactly as it will look in your own post once you write it the same way.

### Headings

Use `##` and `###` for section headers. For example:

## This is a level 2 heading.

### This is a level 3 heading.

When your post starts with `* TOC` and `{:toc}`, every `##` and `###` heading appears automatically in the **Contents** sidebar next to the article, in order, so structure your headings the way you want that outline to read. Don't use a single `#` in your body: that's reserved for the post title itself, which is rendered separately above your content.

### Text formatting

**You can make your text bold**. *You can also make it italic*. `Inline code` and [links](https://github.com/csair-iba) work too.

### Code blocks

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

> The language tag (`cpp` above) drives syntax highlighting, so always include it. Keep examples short and representative of the point you're making rather than pasting an entire file; a reader should be able to see what matters at a glance.

You can also add quotes, as shown above using `>`.

### Images

Put images in `images/` as `.webp` (for raster graphics and screenshots) or `.svg` (for vector diagrams), then reference them using the `/blogs/images/` path:

```markdown
![A short, real description of the image](/blogs/images/your-image.webp)
```

![A sample image that reads Hello, World](/blogs/images/hello-world.webp)

SVG diagrams referenced this way are automatically inlined so they adapt to both light and dark themes. Always write real alt text describing what's in the image; "Diagram" or the filename isn't a description, and it's the only version of the image some readers get.

### Lists

Unordered:

- First point
- Second point

Ordered:

1. First step
2. Second step

### Tables

Separate the columns with pipes and put a row of dashes under the header. A colon in the dashes sets the alignment of a column:

```markdown
| Left aligned | Centred      | Right aligned |
|:-------------|:------------:|--------------:|
| First cell   | Second cell  | 1             |
| Another cell | Another cell | 20            |
```

That renders as:

| Left aligned | Centred | Right aligned |
|:---|:---:|---:|
| First cell | Second cell | 1 |
| Another cell | Another cell | 20 |

Right-align numeric columns so the digits line up, and keep the header cells short.

### Math

Rendered with KaTeX whenever `math: true` is set in frontmatter. Inline, using single dollar signs: the quadratic formula, $x = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}$, solves $ax^2 + bx + c = 0$ for $x$.

Block level, using double dollar signs on their own lines:

$$
a^2 + b^2 = c^2
$$

Matrices work too:

$$
\begin{bmatrix} a & b \\ c & d \end{bmatrix}
\begin{bmatrix} x \\ y \end{bmatrix}
=
\begin{bmatrix} ax + by \\ cx + dy \end{bmatrix}
$$

Fractions, Greek letters, sums, and matrices all work, the same as any LaTeX document.
