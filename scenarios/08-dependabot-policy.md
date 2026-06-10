# Scenario 08 - Organisation Dependabot policy

**Domain 4.0 area:** Configure Dependabot at org scale
**Related labs:** Org security baseline, alert triage SLA

## Situation

`contoso-engineering` has 30 repositories with dependencies across npm, pip, Go modules,
GitHub Actions and a few Docker base images. Today, Dependabot is enabled on three
repositories that individual developers happened to switch on. There is no organisation
policy, no consistent update cadence, and known-vulnerable dependencies are sitting
unpatched in repositories nobody has configured.

You want a single organisation-level policy that makes the secure default automatic, and
you need to be clear about which Dependabot capability solves which problem.

## Task

Recommend an organisation Dependabot policy that sets sensible defaults for all current
and future repositories, and explain the role of each Dependabot capability.

## Consider

The three distinct Dependabot capabilities and what each does:

- **Dependabot alerts** - notify you when a dependency you use has a known vulnerability,
  drawing on the GitHub Advisory Database and the repository's dependency graph. Alerts do
  not change code by themselves.
- **Dependabot security updates** - automatically raise pull requests that bump a
  vulnerable dependency to the minimum non-vulnerable version. Driven by alerts.
- **Dependabot version updates** - keep dependencies current on a schedule you define in
  `dependabot.yml`, independent of whether there is a known vulnerability.

Also consider:

- That **dependency graph** is a prerequisite for Dependabot alerts to work.
- Enabling Dependabot alerts and security updates as the **organisation default for new
  repositories** so coverage does not depend on individual developers.
- The **grouped updates** option to reduce pull request noise (grouping related bumps into
  a single pull request).
- Setting an **auto-triage rules** / alert rules policy to dismiss or snooze low-impact
  alert categories so the team focuses on what matters.
- Where `dependabot.yml` lives (`.github/dependabot.yml`) and that **version updates**
  require this per-repository configuration, while alerts and security updates are toggles.
- The triage SLA: who reviews and merges the security update pull requests, and how fast.
- The ecosystems you must cover (npm, pip, gomod, github-actions, docker) and that each
  needs a `package-ecosystem` entry for version updates.

## Deliverable

Write your recommendation to `answers/08-dependabot-policy.md`.

State which Dependabot capabilities you enable as org defaults, provide a sample
`.github/dependabot.yml` covering the ecosystems in use with a sensible schedule and
grouping, and explain in one line each what alerts, security updates and version updates
contribute. Compare against
[`policies/org-security-baseline.md`](../policies/org-security-baseline.md) and
[`policies/alert-triage-sla.md`](../policies/alert-triage-sla.md).
