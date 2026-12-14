# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Practical updates

### Secure a public repository from the CLI

The free `gh secure` extension checks a public repository's security settings and can configure branch protection, private vulnerability reporting, secret scanning with push protection, Dependabot alerts and security updates, and CodeQL code scanning. Run `gh secure --yes --dry-run` first to preview the settings changes without applying them. [Source: GitHub Blog](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/)

### Route small automation decisions efficiently

GitHub Copilot decision models are in public preview for programmatic and headless use across Copilot plans. They answer structured yes-or-no, multiple-choice, or scoring questions with probabilities, which is useful for focused tasks such as issue escalation or workflow selection. Use `copilot -p --decision` in scripts, or the Copilot SDK's `decisions.ask` for several questions that share context. [Source: GitHub Changelog](https://github.blog/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/)

## Workflow ideas to learn from

- **Summarize issue activity:** The [Daily Issues Report](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md) shows a small scheduled workflow with read-only repository permissions that reports new, resolved, and stale issues.
- **Keep explanations aligned with code:** The [Weekly Comment Sync](https://github.com/github/awesome-copilot/blob/main/workflows/weekly-comment-sync.md) demonstrates a narrow maintenance workflow: inspect recent changes, make text-only documentation updates, and open a draft pull request only when evidence supports a change.
