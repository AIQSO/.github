---
runbook: true
repo: aiqso-dotgithub
status: active
type: docs
updated: 2026-12-01
health: unknown
deploy: not deployed
next: review runbook
owner: aiqso
verdict: keep
---

# aiqso-dotgithub — Runbook

## Purpose

This repository defines AIQSO's GitHub organization profile and shared community-health material. It explains what AIQSO does, why its repositories are private by design, how to contact the business, and how to report security issues. It also stores shared Renovate and CodeRabbit configuration for dependency updates and automated reviews.

## Stack

- Markdown for the repository summary, organization profile, and runbook.
- JSON for Renovate configuration in `renovate.json`.
- YAML for CodeRabbit configuration in `.coderabbit.yaml`.
- GitHub organization-profile and community-health repository conventions.

## Where it runs

There is no application runtime documented in the repository. The Markdown and configuration files are intended for the AIQSO GitHub organization. Whether Renovate or CodeRabbit is currently installed and operating is unknown from the repository alone.

## Run / deploy

No build, application run command, or deployment procedure is documented. The repository contains declarative documentation and configuration.

Validate the JSON configuration and check changed files locally:

```sh
python3 -m json.tool renovate.json >/dev/null
git diff --check
git status --short
git log --oneline -30
```

## Health & recovery

Health is unknown. The repository documents no health endpoint, monitoring check, backup, or recovery procedure. Git history is the only recovery evidence visible in the permitted repository sources.

The configuration declares that Renovate should run before 9 a.m. Monday in `America/Chicago`, with dependency grouping and selected automerge rules requiring a `DevSecOps` status check. CodeRabbit automatic reviews and chat replies are enabled in configuration, while draft reviews are disabled. These are configured behaviors, not proof that either service is currently running.

## Current status

Active: the latest commit is dated 2026-11-09, within 30 days of this runbook update. The most recent commit corrects the founder biography by removing Fortinet from the employer list. Other recent commits repositioned the organization profile around private-by-design work, added an organization-wide security policy and proprietary license, and refreshed this runbook. No runtime or deployment status is established by the repository.

Verdict reason: Keep because this actively maintained repository provides AIQSO's organization-facing documentation and shared automation configuration.

## Links

- Website: https://aiqso.io
- Book a call: https://cal.aiqso.io
- Email: info@aiqso.io
- Security policy: https://github.com/AIQSO/.github/blob/main/SECURITY.md
