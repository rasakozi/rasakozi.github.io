---
hide:
  - navigation
---

# Claude skills

I'm the only technical writer at ONEKEY, and the product ships often. To keep the quality up without slowing down, I turned my own review habits into Claude skills: written instructions that Claude follows the same way every time.

## How they fit into a release

1. **Draft the changelog** from the merged merge requests.
2. **Review each changelog entry** against its issue and the product code.
3. **Check doc changes for technical accuracy** against the product code.
4. **Review the prose** for tone and consistency, with a separate check for the What's new page.

I read every result and decide what to keep.

## The skills

### Changelog

**The problem:** Merge request titles are written for developers, but the changelog is read by customers.

**What it does:** Drafts the release entry from the merged merge requests, then hands it to a review skill that checks each entry against its issue and the code, including the exact labels customers see on screen.

**A rule it enforces:** Name the effect the customer sees, not the fix. In fixes, follow the pattern "Fixed X doing Y".

### Technical review

**The problem:** Docs drift away from the product: a button gets renamed, a field moves, an option is removed.

**What it does:** Checks every UI label, API name, and query field in a docs change against the product code, and points to where it found each one.

**A rule it enforces:** If it can't confirm a claim, it reports it as unverified instead of guessing.

### Prose review

**The problem:** A new page should read like the pages around it.

**What it does:** Compares a change with similar pages for clarity, tone, and structure, and suggests each edit with its reason. A separate version reviews the What's new page, which follows its own pattern.

**A rule it enforces:** Never re-add content I've deleted.

## An example

!!! example "Illustrative example: an invented product, reviewed by the real skill"

    I wrote a changelog for an invented photo-library app, with entries that break the rules on purpose, and ran the changelog review skill on it. It caught every planted mistake. Two of its fixes:

    | Draft | After review |
    |---|---|
    | Fixed ExportService timeout in the PDF renderer when Puppeteer exceeds the 30s page limit on albums with more than 500 photos. | Fixed PDF exports of albums with more than 500 photos timing out. |
    | You can now search again without a crash. | Fixed **Search** crashing when *&lt;trigger from the issue&gt;*. |

    In the second case, the skill couldn't read the issue, so it left a placeholder and asked for the trigger instead of making one up.

## What stays with me

The skills flag problems; I decide what to change. They don't write the docs, and they can't tell whether a page answers the question a customer actually has. Structure, talking to developers, and making sure the prose flows naturally are still my job.
