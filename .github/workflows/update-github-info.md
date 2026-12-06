---
name: update-github-info
on:
  schedule:
    - cron: '0 0 * * *'
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - github
    - github.blog
    - awesome-copilot.github.com
tools:
  web-fetch:
  edit:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
---

# Update GitHub Info

## Purpose
Keep Mona's GitHub Info website current with the latest GitHub news and relevant workflows by fetching updates from the GitHub Blog, Changelog, and Awesome Copilot workflows.

## Task
You are helping maintain Mona's GitHub Info website by pulling the latest information from GitHub's official sources.

## Steps

### 1. Read Mona's Notes
First, read the notes that explain what topics are relevant for this site:
- File: `notes/mona-notes.md`

### 2. Fetch Latest GitHub Blog Updates
Fetch the latest GitHub Blog posts to find relevant news:
- Web fetch: https://github.blog/latest/
- Extract relevant posts and announcements

### 3. Fetch GitHub Changelog
Fetch the GitHub Changelog to find product updates:
- Web fetch: https://github.blog/changelog/

### 4. Fetch Awesome Copilot Workflows
Fetch Awesome Copilot workflows to find relevant resources:
- Web fetch: https://awesome-copilot.github.com/workflows/

### 5. Update the Website Content
Based on the blog posts, changelog entries, and Awesome Copilot workflows:
- Review what Mona's notes say about priorities
- Select the most relevant updates
- Update the file: `site/content/github-info.md`
- Keep the format consistent with existing entries
- Each entry should have: title, brief summary (1-2 sentences), and source link

## Format Guidelines
- Follow the existing style in `site/content/github-info.md`
- Include the source URL for each update
- Keep summaries concise and clear
- Group related updates together when appropriate

## Review Process
When complete:
1. Create a pull request with your changes
2. Do NOT merge the PR automatically
3. In the PR description, include:
   - A list of all sources consulted
   - A summary of each update made
   - Any notes for Mona to review

Mona will review and approve the changes before merging.
