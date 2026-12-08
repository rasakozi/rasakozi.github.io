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

??? note ba-full "See the full page"

    <div class="ba" markdown>
    <div class="before" markdown>
    **Sharing albums with other people**

    In order to be able to share an album, you will first need to open it. Sharing is a really powerful feature that basically allows you to let other people see your photos without them needing an account.

    Steps:

    1. Open the album you would like to share.
    2. Click **Share** → **<mark>Share link</mark>**. The link is copied to your clipboard.
    3. Send the link to the people you want to share with.

    Please note that links expire after <mark>7 days</mark>. <mark>Any user who can see the album</mark> can create a link.
    </div>
    <div class="after" markdown>
    **Sharing albums with other people**

    In order to be able to share an album, you will first need to open it. Sharing is a really powerful feature that basically allows you to let other people see your photos without them needing an account.

    Steps:

    1. Open the album you would like to share.
    2. Click **Share** → **<mark>Copy link</mark>**. The link is copied to your clipboard.
    3. Send the link to the people you want to share with.

    Please note that links expire after <mark>30 days</mark>. <mark>Only the album owner</mark> can create a link.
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

??? note ba-full "See the full page"

    <div class="ba" markdown>
    <div class="before" markdown>
    **Sharing albums with other people**

    In order to be able to share an album, you will first need to open it. Sharing is a really powerful feature that basically allows you to let other people see your photos without them needing an account.

    Steps:

    1. Open the album you would like to share.
    2. Click **Share** → **Share link**. The link is copied to your clipboard.
    3. Send the link to the people you want to share with.

    Please note that links expire after 7 days. Any user who can see the album can create a link.
    </div>
    <div class="after" markdown>
    **Share an album**

    Share an album with a link so people can see its photos without a Lumen account.

    1. Open the album.
    2. Click **Share** → **Copy link**.
    3. Send the link to the people you want to share with.

    Links expire after 30 days. Only the album's owner can create a link.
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

??? note ba-full "See the full changelog section"

    <div class="ba" markdown>
    <div class="before" markdown>
    **v3.4.0**

    New Functionality

    - **Sharing**
        - Added album sharing. Users will be able to share an album through a link, which expires after 7 days unless an admin enforces a longer limit under Settings > Sharing. (#812)
    - **UI**
        - Upgraded React to v19 and migrated the AlbumGrid component to the new rendering API. (#820)

    Fixes

    - **Export**
        - Fixed ExportService timeout in the PDF renderer when Puppeteer exceeds the 30s page limit on albums with more than 500 photos. (#805)
    - **Search**
        - You can now search again without a crash. (#809)
    - **Security**
        - Fixed an XSS vulnerability where an attacker could inject a malicious script through the album title. (#811)
    </div>
    <div class="after" markdown>
    **v3.4.0**

    New Functionality

    - **Sharing**
        - You can now share an album through a link. The link expires after 7 days unless an admin sets a longer expiry in **Settings → Sharing**. (#812)

    Fixes

    - **Export**
        - Fixed PDF exports of albums with more than 500 photos timing out. (#805)
    - **Search**
        - Fixed **Search** crashing when &lt;trigger from #809&gt;. (#809)
    - **Security**
        - Fixed album titles where entered text could run as a script when the album was opened. (#811)
    </div>
    </div>

## What stays with me

The skills draft and flag; I review every change before it ships. They can't tell whether a page answers the question a customer actually has. Structure, talking to developers, and making sure the prose flows naturally are still my job.
