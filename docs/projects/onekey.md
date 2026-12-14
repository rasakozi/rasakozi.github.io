# ONEKEY documentation

<p class="role">Built with MkDocs (Material)</p>

ONEKEY is a cybersecurity platform that analyzes the firmware of connected devices, identifying the software components inside and their known vulnerabilities. I'm the sole author and maintainer of its documentation.

[Visit the ONEKEY docs :lucide-external-link:](https://docs.onekey.com/){ .md-button .md-button--primary target="_blank" rel="noopener" }

## The starting point

When I joined in 2024, the documentation was a single Word-style document. It was hard to search, hard to link to, and hard to keep up to date with a product that ships often.

## First steps

- **Rebuilt the docs as a docs-as-code site.** I moved the content to Markdown in Git, published with MkDocs (Material), and set up the structure from scratch.
- **Audited the existing docs.** I compared them with the product and talked to developers and product managers to find the features and workflows the docs didn't cover.
- **Turned the gaps into a prioritized backlog**, and worked through it while also rewriting the existing content.

The result covers the whole platform now, including:

- firmware extraction
- SBOM and component management
- vulnerability management
- CI/CD integration
- REST and GraphQL APIs
- ONEKEY Query Language

## Keeping the docs up to date

- **Documenting new features from planning to release.** For bigger features, I join the planning meeting one to two months ahead and ask questions until I understand how the feature will help customers. I then keep an eye on the dev tickets, and start writing when the frontend work reaches review.
- **Handling the other writing around each release.** I write the changelog and the [What's new](https://docs.onekey.com/whats-new/release/){ target="_blank" rel="noopener" } page, with a [Claude skill](../ai-workflows.md) drafting the changelog and me rewriting each entry so the customers are in focus. I also fix unclear UI labels and messages flagged by the team in the product itself.
- **Catching smaller changes.** Writing the changelog means I see every change in a release, including small ones nobody opened a docs ticket for. I document the quick ones right away, in one batch, and add the rest to the docs backlog.
