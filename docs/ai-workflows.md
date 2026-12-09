---
hide:
  - navigation
---

# AI workflows

I'm the only technical writer at ONEKEY, and the product ships often. To keep the quality up without letting the docs fall behind, I turned my own review habits into **Claude skills**: written instructions that Claude follows on every run.

To show them in action here, I built Lumen, an invented photo-sharing app. It has a small frontend, where the album toolbar and the sharing settings live, and two published docs pages: *Create an album* and *Export an album*. For its next release, I wrote a new *Share an album* page and a changelog draft, planted mistakes in both, and ran my skills on them.

## Technical review

Before a docs change goes out, this skill checks every UI label, setting, and value against the product code, and points to the line that proves each error. What it can't confirm, it lists as unverified instead of guessing.

In Lumen's code, the menu item is labeled **Copy link**, and links expire after 30 days. The draft page got both wrong:

<div class="ba" markdown>
<div class="before" markdown>
Click **Share** → **Share link**.

Links expire after 7 days.
</div>
<div class="after" markdown>
Click **Share** → **Copy link**.

Links expire after 30 days.
</div>
</div>

## Prose review

This skill learns the style of the existing docs, then suggests edits to wording, tone, and structure, each with its reason, so new content matches it, whether it's a whole new page or just a new paragraph.

The published Lumen pages use short, task-based titles and plain steps. The draft page didn't:

<div class="ba" markdown>
<div class="before" markdown>
**Sharing albums with other people**

<ol><li>Open the album you would like to share.</li><li class="ba-more"></li></ol>
</div>
<div class="after" markdown>
**Share an album**

<ol><li>Open the album.</li><li class="ba-more"></li></ol>
</div>
</div>

## Changelog

This skill reads the merge requests and tickets in a release and drafts the changelog entries. A second skill then checks every entry against its ticket and code change, so it describes what the customer sees and leaves internal details out.

One entry in the draft changelog described the fix from a developer's point of view, naming internal services and limits:

<div class="ba" markdown>
<div class="before" markdown>
Fixed ExportService timeout in the PDF renderer when Puppeteer exceeds the 30s page limit on albums with more than 500 photos.
</div>
<div class="after" markdown>
Fixed PDF exports of albums with more than 500 photos timing out.
</div>
</div>

## What stays with me

The skills draft and flag; I review every change before it ships. They can't tell whether a page answers the question a customer actually has. Shaping the structure, owning technical correctness, and making sure the prose flows naturally are still my job.
