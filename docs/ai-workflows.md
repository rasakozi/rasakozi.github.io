---
hide:
  - navigation
---

# AI workflows

I'm the only technical writer at ONEKEY, and the product ships often. To keep the quality up without slowing down, I turned my own review habits into **Claude skills**: written instructions that Claude follows on every run.

To show them in action, I built a small stand-in: an invented photo-sharing app with its own code, docs pages, and a changelog draft. I planted mistakes in it on purpose, then ran the same skills I use at work. In each pair below, the red box shows the planted mistake and the green box shows the skill's fix.

## Technical review

Before a docs change goes out, this skill checks every UI label, setting, and value in it against the product code, and points to the line that proves each error. What it can't confirm, it lists as unverified instead of guessing.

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

This skill reads the neighboring pages first, then suggests edits, each with its reason, so a new page matches their tone and structure.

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

This skill reads the merge requests and tickets in a release and drafts the changelog entry. A second skill then checks every entry against its issue and the code, so it names what the customer sees and leaves internal details out.

<div class="ba" markdown>
<div class="before" markdown>
Fixed ExportService timeout in the PDF renderer when Puppeteer exceeds the 30s page limit on albums with more than 500 photos.
</div>
<div class="after" markdown>
Fixed PDF exports of albums with more than 500 photos timing out.
</div>
</div>

## What stays with me

The skills draft and flag; I review every change before it ships. They can't tell whether a page answers the question a customer actually has. Structure, talking to developers, and making sure the prose flows naturally are still my job.
