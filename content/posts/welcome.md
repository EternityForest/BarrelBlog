# Welcome to BarrelBlog

This post has **no front matter at all** — no `title`, no `date`, nothing. BarrelBlog figures everything out:

- The title above comes from the first `# Heading` in the Markdown.
- The date comes from the last git commit that touched this file (falling back to the file's modification time).
- The summary on the home page is this first paragraph.

Just write plain GitHub-flavored Markdown and drop the file in a folder. Folders under `posts/` are categories: this file sits directly in `posts/`, so it appears on the home page and under Posts, but in no category.

Try the GitHub-flavored bits — a table:

| Feature            | GFM support |
| ------------------ | ----------- |
| Tables             | yes         |
| ~~Strikethrough~~  | yes         |
| Task lists         | below       |

- [x] Writing Markdown
- [ ] Publishing to GitHub Pages

```sh
# And fenced code blocks with syntax highlighting
hugo server
```
