# Contributing to VolcMC

## Pull requests

Use a short-lived feature or fix branch and open a pull request into the repository's default branch. Keep each change focused and describe the resulting behavior and why it is needed. Source changes must go through a pull request and the repository's required CI checks, including changes by administrators. Resolve review conversations before merging. Pull requests are squash-merged, and merged branches are deleted automatically.

## Project documentation and checks

Start with the project's README for setup, layout, and checks. A repository's own `CONTRIBUTING.md` or agent instructions (`CLAUDE.md`, `AGENTS.md`) take precedence over this guide. Run the relevant checks before opening a pull request, and state anything that could not be verified. Keep lockfiles and pinned versions synchronized with dependency changes.

## Minecraft and Hypixel

These are fan projects. Keep Minecraft's notice, "NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT", where users will see it, as Minecraft's [usage guidelines](https://www.minecraft.net/en-us/usage-guidelines) ask, and don't present a project as endorsed by Hypixel.

Mods and modules for Hypixel must follow Hypixel's rules on allowed modifications. Respect the Hypixel API's terms and rate limits, and keep API keys and other credentials in Actions secrets or local configuration, never in the repository.

## Issues and security

Report bugs and propose features through issues in the affected repository. For a vulnerability, use the repository's private vulnerability reporting when it is enabled. Otherwise, open an issue asking for a private contact, without posting sensitive details publicly.

## Shared community repository

The `volcmc/.github` repository hosts this guide, the default `PULL_REQUEST_TEMPLATE.md`, and the organization profile in `profile/README.md`. GitHub uses them in any repository that has no file of its own. Its `.github/rulesets/main.json` describes protection for this repository alone; it does not configure other repositories.

This repository contains community documents rather than application code and has no CI workflow. Review Markdown links and content before merging. Changes to shared guidance should apply across projects; keep project commands and data contracts in the affected repository.
