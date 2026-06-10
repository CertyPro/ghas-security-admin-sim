# Scenario 01 - Organisation security rollout

**Domain 4.0 area:** Configure organisation-level security settings
**Related labs:** GHAS rollout plan, alert triage SLA

## Situation

You have just been made an organisation owner of `contoso-engineering`, a GitHub
Enterprise Cloud organisation with 30 repositories and roughly 60 developers across
six teams. GitHub Advanced Security has been purchased and the licences are
available, but nothing has been turned on yet.

The repositories are a mixed estate:

- 8 are actively developed product services (Node.js, Go and Python).
- 12 are internal tooling and libraries with occasional commits.
- 6 are archived or read-only reference repositories.
- 4 are brand new and almost empty.

Leadership wants GHAS "switched on everywhere" by the end of the quarter, but the
platform team is worried about a flood of alerts, broken pull requests and developers
losing confidence in the new tooling on day one.

You have a GHAS licence count that comfortably covers the active committers but is not
unlimited, so you cannot waste seats on repositories nobody touches.

## Task

Produce a phased rollout plan that enables GitHub Advanced Security across the estate
in a controlled order, protects developer trust, and uses licences efficiently.

## Consider

- The difference between **Code Security** (code scanning, Dependabot, supply chain)
  and **Secret Protection** (secret scanning, push protection), which are now licensed
  and enabled as separate products.
- Which features can be enabled **without consuming a committer licence** (for example,
  Dependabot alerts and secret scanning push protection on public repos), and which
  consume GHAS seats.
- Setting sensible **defaults for new repositories** at the organisation level so the
  four empty repos and any future repos inherit the baseline automatically.
- The order of enablement: which repositories form a low-risk **pilot**, and how you
  expand from there.
- Turning on **push protection** before, with, or after backfilling historical secret
  scanning, and how to avoid blocking every developer at once.
- How you will **measure** rollout progress (coverage and enablement views in the
  security overview).
- Whether to enable features **retroactively** on archived repositories at all.
- A communications plan: what developers are told before each phase begins.
- An alert triage capacity check: who looks at the alerts the rollout will surface, and
  against what SLA.

## Deliverable

Write your recommendation to `answers/01-org-security-rollout.md`.

Use [`answer-templates/rollout-plan-template.md`](../answer-templates/rollout-plan-template.md)
as your structure. Your plan should include at least three phases, name which feature is
enabled in each phase and on which repository group, and state how licences are
allocated. When you are done, compare your answer with the worked example in
[`answer-templates/01-org-security-rollout-worked-example.md`](../answer-templates/01-org-security-rollout-worked-example.md)
and the framework in [`policies/ghas-rollout-plan.md`](../policies/ghas-rollout-plan.md).
