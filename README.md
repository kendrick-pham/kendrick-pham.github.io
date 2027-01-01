# Portfolio and blog

Built with [Jekyll](https://jekyllrb.com) and served by GitHub Pages.

- **Pages:** `index.html`, `work/`, `blog/`, `about/`, with text in `_data/work.yml` and `_data/before.yml`
- **Posts:** one file each in `_posts/`. [WRITING.md](WRITING.md) shows how to add one
- **Look:** `assets/css/site.css`, colours at the very top. Drawings are in `_includes/` (`storm.svg`, `bolt.svg`, `pics/`)
- **GitHub username:** `github_username` in `_config.yml`, the only place it is set

Nothing goes straight to `master`. A pull request runs the checks and gets its own preview address. Merging it publishes the site.

## One-time setup

The private word list stays on your machine, outside this repo:

```bash
mkdir -p ~/.config/blog
cp /path/to/private-terms.txt ~/.config/blog/
chmod +x .githooks/pre-push bin/*
git config core.hooksPath .githooks
```

From then on, `git push` stops if anything in it contains a listed word. Edits made on github.com skip this check.

## Look at it locally (optional)

The preview on each pull request does the same job. To run it yourself, install the Ruby version in `.ruby-version`, then:

```bash
bundle install
bundle exec jekyll serve --livereload
```
