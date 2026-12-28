---
name: update-github-info
description: Draft practical GitHub Info website updates for Mona to review.
intent: Keep Mona's GitHub Info website current with practical, sourced GitHub updates.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    draft: false
    fallback-as-issue: false
---

# Update Mona's GitHub Info website

1. Read `notes/mona-notes.md` and `site/content/github-info.md`.
2. Web fetch the GitHub Blog at https://github.blog/latest/ and the GitHub
   Changelog at https://github.blog/changelog/. Also web fetch Awesome Copilot
   workflows at https://awesome-copilot.github.com/workflows/.
3. Update `site/content/github-info.md` with short, practical, relevant
   information for developers. Follow Mona's notes and link to the original
   sources for changes drawn from the GitHub Blog, GitHub Changelog, or Awesome
   Copilot workflows.
4. Use the `create-pull-request` safe output to open a pull request for Mona to
   review. Summarize the changes and their sources in the pull request. Never
   write directly to `main`.

If there are no meaningful updates, call `noop` with a brief explanation. If
required notes or sources cannot be read, call `report_incomplete` instead of
guessing or creating a pull request.
