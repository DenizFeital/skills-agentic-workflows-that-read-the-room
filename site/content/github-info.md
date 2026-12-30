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

## Latest GitHub Updates

### Share agent skills with your team

Copilot skills are folders with a `SKILL.md` file that tell Copilot when and how to do a task. To share one, open a pull request that adds `.github/skills/<name>/SKILL.md`, so teammates can review and improve the instructions.

Source: [GitHub Blog, December 21, 2026](https://github.blog/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)

### Attach evidence to pull requests with artifacts

Pull requests now have an Artifacts tab for Markdown or HTML evidence, such as screenshots, performance reports, and code tours, each tied to a specific commit. It is in public preview: turn on "Pull Request Artifacts" in the Feature Preview tab.

Source: [GitHub Changelog, December 15, 2026](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview/)

### Wait for pull request events from the terminal

`gh event listen` with a pull request URL waits for an event such as a submitted review, prints it as JSON, and exits after the first event by default. Use it in scripts instead of polling. It needs GitHub CLI v2.105.0 or later and access to Event Streams, which is in preview.

Source: [GitHub Changelog, November 18, 2026](https://github.blog/changelog/2026-11-19-wait-for-pull-request-events-with-github-cli/)

### GitHub Agentic Workflows is generally available

You describe an automation in a natural-language Markdown file, and GitHub Agentic Workflows compiles it into standard GitHub Actions YAML. Workflows run on your existing runners with read-only permissions by default. The default Copilot CLI engine requires a Copilot license.

Source: [GitHub Changelog, October 28, 2026](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/)
