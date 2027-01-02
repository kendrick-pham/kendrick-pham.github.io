---
name: new-post
description: Start a new blog post in this Jekyll site from the template, with the right file name and media folder. Use when asked to write, draft or add a post.
---

Start a post titled: $ARGUMENTS

1. Make the slug from the title: lower case, only `a-z`, `0-9` and `-`. If no title was given, ask for one.
2. Branch from an up-to-date `master`: `git switch master && git pull && git switch -c post/<slug>`.
3. Copy `_templates/post.md` to `_posts/<today as YYYY-MM-DD>-<slug>.md`, with today in Vietnam time. A later date or time hides the post until the first build after it.
4. Fill the front matter: `title` (not the template's), `date` (the output of `TZ=Asia/Ho_Chi_Minh date '+%Y-%m-%d %H:%M:%S %z'`; keep it when you edit the post later), `description`, `tldr` (list), `tags` (list), `image` (a 1200 × 630 PNG, see `WRITING.md`). Drop `cover` and `cover_alt` if there is no picture.
5. Keep the order title, TL;DR, details, `## Conclusion`. Replace every `my-post` path in the template.
6. Put pictures and clips in `assets/posts/<slug>/`. Every `figure.html` and `video.html` include needs `alt`.
7. Run `ruby bin/check-posts` and fix what it reports.
8. Stop there. Do not commit, push or open the pull request unless asked: the branch and preview are public from the first push.
