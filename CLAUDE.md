# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## GitHub account

- This repo belongs to the personal account **`kendrick-pham`** (`kendrick-pham/kendrick-pham.github.io`). Use it for every git and `gh` action here, and no other account.
- Before any push or `gh` write, check `gh api user --jq .login` prints `kendrick-pham`. The machine's default `gh` account and global git identity are a different account.
- Commits use the repo-local identity `Kendrick Pham` with that account's GitHub noreply email (`<id>+kendrick-pham@users.noreply.github.com`). Set it with `git config` in this repo, never with `--global`.

## Everything is public

- The branch, the pull request and its preview are readable by anyone from the first push. Name no employer, model, agent, harness or other private work detail in posts, commit messages or file names.
- `.githooks/pre-push` stops a push that contains a listed private word. It only runs after `git config core.hooksPath .githooks`, and it fails closed when the word list (`~/.config/blog/private-terms.txt`, or `$PRIVATE_TERMS`) is missing. Never add that list to the repo and never bypass the hook with `--no-verify`.

## Commands

- Check posts: `ruby bin/check-posts`
- Lint posts: `npx --yes markdownlint-cli2 "_posts/**/*.md"` (rules in `.markdownlint.json`; not part of CI)
- Build into `_site/`: `bash bin/build` (or `bash bin/build /pr-preview/pr-N` for a sub-path). Needs the Ruby in `.ruby-version` and `bundle install`.
- Internal links: `bundle exec htmlproofer _site --disable-external --no-enforce-https`
- Local preview: `bundle exec jekyll serve --livereload`

## Workflow

- The default branch is `master`, not `main`. Nothing goes straight to it: branch, open a pull request, read the preview linked in the PR comment, then merge.
- The CI jobs `check` and `secrets` in `.github/workflows/pull-request.yml` must keep those names. The ruleset in `.github/main-rules.json` waits for them by name. `secrets` (gitleaks) fails a pull request that contains a key or token.
- Writing a post: follow @WRITING.md. Start from `_templates/post.md`.

## Gotchas

- Every internal link and asset path in templates goes through `| relative_url`, or PR previews under `/pr-preview/pr-N` break.
- `github_username` in `_config.yml` is the only place the username is set. `bin/build` derives the site URL from it.
- `future: false`: a post dated after the build day is not published until a later build.
- The "edit" link in `_layouts/post.html` hard-codes `/edit/master/`.
