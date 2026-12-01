# billhinchencopy.com

The whole site: home page (with prices), portfolio, and the rant & reason blog. GitHub Pages builds it automatically every time something changes. There's nothing to install.

## Write a new blog post

1. Open the `_posts` folder and click **Add file → Create new file**.
2. Name it with the date and a short slug: `2026-12-05-my-new-post.md`. The slug becomes the web address (`/blog/my-new-post`).
3. Paste this at the top, then write underneath it:

```
---
title: "My new post"
subtitle: "An optional one-line standfirst"
---

Your words here. A blank line starts a new paragraph.

## A subheading

**Bold**, *italic*, [a link](https://example.com).

> A quote.
```

4. Click **Commit changes**. The post goes live in a minute or two.

To edit a post, open its file, click the pencil, change it and commit. To take a post down, delete the file.

## Other things you might change

- **Email address:** one line in `_config.yml`.
- **Prices and home page text:** `index.html` (the words sit between the tags, so edit around them).
- **Portfolio:** `portfolio.md`, which is plain Markdown like the posts.
- **Colours:** the top line of `_includes/style.css`.

## Images

Put them in an `images` folder and add them with `![What it shows](/images/file.jpg)`. Keep them small (under 200 KB, roughly 1,600 px wide at most) so pages stay fast.
