---
tags: ["markdown", "meta"]
---
# Writing posts with no front matter

Everything on this site is optional. A post is just a `.md` file:

1. **Title** — front-matter `title` if present, else the first `# H1`, else the humanized file name (`my-deep_post.md` becomes “My deep post”).
2. **Date** — front-matter `date` if present, else the last git commit touching the file, else the file's modification time. Editing and committing a post therefore bumps it back to the top of the blog.
3. **Summary** — front-matter `description` if present, else the first paragraph.

The only front matter shown here is `tags:` — tags are the one optional taxonomy, completely separate from categories:

- **Categories = folders.** `posts/guides/markdown-guide.md` belongs to Guides because of where it lives. No `categories:` key anywhere.
- **Tags = front matter.** Add `tags: ["markdown"]` when you want cross-cutting labels (quote values like `"y"`/`"n"` so YAML doesn't read them as booleans).

> Tip: you *may* still set `title`, `date`, `lastmod`, or `description` in front matter to override any fallback. Drafts work too: `draft: true`.
