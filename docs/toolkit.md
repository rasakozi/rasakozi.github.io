---
hide:
  - navigation
---

# Toolkit

I've done most of my work with three tools. Each one suits a different kind of documentation.

## MkDocs and Material (docs-as-code)

I write in Markdown, keep the docs in Git, and publish them with MkDocs and the Material for MkDocs theme.

- **The docs go through the same process as the code.** Doc changes are reviewed in merge requests, next to the code changes they describe. Developers can review a page, or fix a typo themselves, without learning a separate tool.
- **Shipping an update is quick.** Edit a Markdown file, merge it, and the site rebuilds. There's no manual export step, so small fixes go out the same day.
- **Plain text is easy to work with.** Markdown diffs cleanly, so every change is visible in review, and it can be edited in any editor.
- **Readers get a lot without extra work.** Material comes with built-in search, navigation, callouts, content tabs, and tooltips. For example, the [Component detection](https://docs.onekey.com/platform-guide/how-analyze/components/){ target="_blank" rel="noopener" } page uses content tabs to show each detection method without making readers scroll past the others.

## MadCap Flare

Flare is an XML-based authoring tool built for single-sourcing: writing content once and publishing it in many places.

- **One topic, many documents.** Each topic is a self-contained XML file. For the DM580, I wrote the mounting procedure once and added it to the tables of contents of both the quick reference guide and the full manual.
- **Conditional text for product families.** One Flare project can hold the docs for several models, with condition tags deciding what appears in each model's output. I worked this way in the DataMan x80 project, where the DM280 and DM282 share most of their documentation.
- **Snippets and variables.** Reusable content blocks and values, such as product names, are maintained in one place, so a change updates every document that uses them.
- **Several outputs from one source.** The same project publishes both PDF manuals and HTML5 help.

The Flare projects at Cognex were kept in Git too, so I worked with feature branches and reviews there as well.

## Claude

I build Claude skills for the repetitive parts of the job:

- **Technical review**: checks every UI label, API name, and OQL field in a docs change against the product code. Anything it can't confirm, it reports as unverified instead of guessing.
- **Prose review**: compares a change with similar pages for tone and structure, with a separate version for the What's new page.
- **Changelog**: drafts the release entry from merged merge requests, then checks each entry against its issue so it describes what customers see.

A skill is a written set of instructions, so it applies the same rules every time, such as using the exact UI labels and keeping internal tool names out of customer-facing text. The skills don't write the docs for me. They catch what I'd otherwise catch on a third read, so I can spend that time on structure, talking to developers, and making sure the prose flows naturally.

<!-- TODO: link a cleaned-up example skill once it's published -->
