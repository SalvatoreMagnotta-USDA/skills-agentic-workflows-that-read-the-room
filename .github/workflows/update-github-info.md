---
name: update-github-info
description: Draft practical updates for Mona's GitHub Info website from official GitHub sources.
intent: Keep Mona's GitHub Info website practically up to date using official GitHub sources while preserving review before publishing.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
strict: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and `site/content/github-info.md` before drafting
changes. Use Mona's notes to guide the content and preserve useful existing
material.

Fetch and review these official sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Choose only new, relevant updates that help readers learn GitHub faster. Update
`site/content/github-info.md` with concise, practical summaries. Identify the
source for each update with a link to the relevant Blog, Changelog, or Awesome
Copilot item. Use relevant Awesome Copilot workflows as inspiration for
practical GitHub guidance. Do not add unsupported claims or duplicate existing
content.

When there is a meaningful update, create a draft pull request for Mona to
review. Use a title that mentions Mona or GitHub Info, and rely on
`safe-outputs` with `create-pull-request`; do not write directly to `main`.
Only the website content file is allowed in the pull request. If there is no
meaningful new update, make no changes and call `noop` with a brief reason.
