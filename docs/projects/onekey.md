# ONEKEY documentation

<p class="role">Built with MkDocs (Material)</p>

ONEKEY is a cybersecurity platform that analyzes the firmware of connected devices, identifying the software components inside and their known vulnerabilities. I'm the sole author and maintainer of its documentation.

[Visit the ONEKEY docs :lucide-external-link:](https://docs.onekey.com/){ .md-button .md-button--primary target="_blank" rel="noopener" }

## The starting point

When I joined, the documentation was a single Word-style document. It was hard to search, hard to link to, and hard to keep up to date with a product that ships often.

## First steps

- **Rebuilt the docs as a docs-as-code site.** I moved the content to Markdown in Git, published with MkDocs (Material), and set up the structure from scratch.
- **Audited the existing docs.** I compared them with the product and talked to developers and product managers to find the features and workflows they didn't cover.
- **Turned the gaps into a prioritized backlog**, and worked through it while rewriting the existing content.

The result covers the whole platform, including:

- firmware extraction
- SBOM and component management
- vulnerability management
- CI/CD integration
- REST and GraphQL APIs
- ONEKEY Query Language

## Keeping the docs up to date

- **Document new features from planning to release.** For bigger features, I join the planning meeting one to two months ahead and ask questions until I understand the idea and how it will help customers. I then follow the tickets, and start writing when the frontend work reaches review.
- **Write the changelog and the [What's new](https://docs.onekey.com/whats-new/release/){ target="_blank" rel="noopener" } page for every release.** I draft the changelog from the merged merge requests, then check each entry against its issue so it describes what customers actually see.
- **Improve UI text wherever I find it.** I fix unclear labels and messages I spot while using the platform, pick up tickets the team opens for them, and help developers when they're unsure how to word something.

[Claude skills](../toolkit.md#claude) I built handle the routine checks: reviewing prose against the style guide, comparing doc changes with the product code, and drafting the changelog.
