---
on:
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
  model: gpt-5-mini
network:
  allowed:
    - defaults
    - github
tools:
  web-fetch:
  edit:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
---

# Update Mona's GitHub Info website

## Purpose
Keep Mona's GitHub Info website current with the latest GitHub news.

## Sources to consult
1. Mona's notes in the `notes/` folder.
2. The GitHub Blog: https://github.blog/
3. The GitHub Changelog: https://github.blog/changelog/

## Steps
1. Read Mona's notes to understand the site's audience and topics.
2. Review recent posts on the GitHub Blog and GitHub Changelog.
3. Pick the updates that are relevant to Mona's site.
4. Draft the website changes.

## Files you may modify
Only files inside the `site/` folder. Do not change anything else.

## Format of changes
Short, clear entries that match the existing style of the site. Each entry has a title, a one or two sentence summary, and a link to its source.

## Review process
Open a pull request with the changes. Do not merge it. In the PR description, list every source used and every update made, so a human can review and approve it.
