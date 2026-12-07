---
hide:
  - navigation
---

# Claude skills

I'm the only technical writer at ONEKEY, and the product ships often. To keep the quality up without slowing down, I turned my own review habits into Claude skills: written instructions that Claude follows on every run.

The examples below come from test runs. I ran each skill on an invented photo app with mistakes planted on purpose, and each skill caught every one.

## Changelog

The skill reads the merge requests and tickets in a release and drafts the changelog entry. A second skill then checks every entry against its issue and the code, so it names what the customer sees and leaves internal details out.

<div class="ba" markdown>
<div class="before" markdown>
<span class="label">Draft</span>

Fixed ExportService timeout in the PDF renderer when Puppeteer exceeds the 30s page limit on albums with more than 500 photos.
</div>
<div class="after" markdown>
<span class="label">After review</span>

Fixed PDF exports of albums with more than 500 photos timing out.
</div>
</div>

## Technical review

Before a docs change goes out, this skill checks every UI label, setting, and value in it against the product code, and points to the line that proves each error. What it can't confirm, it lists as unverified instead of guessing.

<div class="ba" markdown>
<div class="before" markdown>
<span class="label">In the docs</span>

Click **Share** → **Share link**.

Links expire after 7 days.
</div>
<div class="after" markdown>
<span class="label">Corrected from the code</span>

Click **Share** → **Copy link**.

Links expire after 30 days.
</div>
</div>

## Prose review

This skill reads the neighboring pages first, then suggests edits, each with its reason, so a new page matches their tone and structure. A separate version does the same for the What's new page.

<div class="ba" markdown>
<div class="before" markdown>
<span class="label">Draft</span>

In order to be able to share an album, you will first need to open it. Sharing is a really powerful feature that basically allows you to let other people see your photos without them needing an account.
</div>
<div class="after" markdown>
<span class="label">Suggested</span>

Share an album with a link so people can see its photos without a Lumen account.
</div>
</div>

## What stays with me

The skills draft and flag; I review every change before it ships. They can't tell whether a page answers the question a customer actually has. Structure, talking to developers, and making sure the prose flows naturally are still my job.
