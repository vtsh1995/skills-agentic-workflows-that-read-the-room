---
name: update-github-info
description: Keep the GitHub Info page current with concise, practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page useful and current with concise, verified updates from official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
network:
  allowed:
    - defaults
    - github.blog
    - blog.github.com
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    max: 1
    draft: false
    reviewers:
      - mona
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch both
https://github.blog/latest/ and https://github.blog/changelog/ for current,
official source material. Also web fetch
https://awesome-copilot.github.com/workflows/ for Awesome Copilot workflows.

Select only timely items that help developers learn GitHub faster. Update
`site/content/github-info.md` in its existing style with short, practical
summaries and direct source links for every new item. Verify each claim against
the fetched source, preserve useful existing content, and do not invent facts or
duplicate an item already covered on the page.

If sources cannot be fetched or the required files cannot be read, use
`report_incomplete` and explain what is unavailable. If there are no worthwhile
new updates, use `noop` with a brief reason. When the page changes, use
`create-pull-request` to open a pull request for Mona
to review, containing only `site/content/github-info.md`, with a concise
summary. Never write directly to the default branch.
