# Scenario 09 - Enterprise security dashboard

**Domain 4.0 area:** Monitor security at scale
**Related labs:** Org security baseline, alert triage SLA

## Situation

Three months after rolling GHAS out across `contoso-engineering`, the CISO asks you for a
monthly security posture report. They want to know, across all 30 repositories:

- How many open code scanning, secret scanning and Dependabot alerts there are, and
  whether the trend is improving or getting worse.
- Which repositories have the **most** open alerts and which are the worst offenders.
- Whether every repository that should have GHAS features enabled actually does
  (**coverage and enablement**).
- How long alerts are taking to be resolved against the agreed SLA.

You currently produce this by hand, opening each repository one at a time, which takes a
day and is out of date by the time it is finished. There must be a better way.

## Task

Recommend how to use the GitHub **security overview** to produce this report at the
organisation (or enterprise) level, and define the metrics the monthly report should
contain.

## Consider

- The **security overview** dashboard, available at the organisation and enterprise level,
  which aggregates alerts across all repositories without opening each one.
- The views the security overview provides:
  - **Overview / dashboard** - aggregated alert counts and trends over time.
  - **Coverage / enablement** - which repositories have each GHAS feature enabled, so you
    can spot gaps in protection.
  - **Risk** and **Alerts** views - open alerts grouped by repository, severity, tool and
    age, with filtering.
  - **Secret scanning** and **Dependabot** specific views.
- Filtering by tool (code scanning, secret scanning, Dependabot), severity, repository,
  team and time window.
- Using the security overview to find **enablement gaps**, for example a repository where
  push protection or code scanning is off, which is exactly the coverage your rollout
  (scenario 01) was meant to close.
- Mean time to remediation and how it maps to the
  [alert triage SLA](../policies/alert-triage-sla.md).
- That the **enterprise**-level security overview rolls multiple organisations together for
  a single CISO-level view, and what extra access that requires.
- Exporting or capturing the figures for the monthly report, and which numbers actually
  drive action versus which are vanity metrics.

## Deliverable

Write your recommendation to `answers/09-enterprise-security-dashboard.md`.

Define a monthly report: the specific metrics you would pull from the security overview,
which view supplies each one, how you identify enablement gaps and worst-offender
repositories, and how you tie remediation times back to the SLA. Compare against
[`policies/alert-triage-sla.md`](../policies/alert-triage-sla.md) and
[`policies/org-security-baseline.md`](../policies/org-security-baseline.md).
