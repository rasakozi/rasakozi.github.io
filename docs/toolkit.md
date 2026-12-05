---
hide:
  - navigation
---

# Toolkit

## Docs-as-code

I write in Markdown, keep the docs in Git, and publish them with a static site generator. That means the docs go through the same tools as the code: branches, merge requests, review, and a build that fails if something breaks. It also means a developer can fix a typo without asking me for access to anything.

## Finding out what to document

Good docs start before the writing. I sit in standups and feature planning meetings, follow the tickets, and ask developers directly. By the time a feature ships, I want to know who it's for and what they'll try to do with it.

## AI-assisted writing

I build Claude skills for the repetitive parts of the job:

- **Editing prose**: checking drafts against the style guide.
- **Technical accuracy**: comparing documentation updates against what actually changed.
- **Changelog drafts**: turning merged work into a first draft I then edit.

The skills don't write the docs for me. They catch what I'd otherwise catch on a third read, so I can spend that time on structure and on the questions only a person can ask.

<!-- TODO: link a cleaned-up example skill once it's published -->

## This site

This portfolio is a small docs-as-code project too: written in Markdown, built with [Zensical](https://zensical.org/) (the successor to Material for MkDocs), versioned in Git, and published to GitHub Pages by a GitHub Actions workflow on every push.

<!-- TODO: link the GitHub repo once it's public -->
