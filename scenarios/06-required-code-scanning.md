# Scenario 06 - Require code scanning results before merge

**Domain 4.0 area:** Require code scanning before merge
**Related labs:** Repository security baseline, alert triage SLA

## Situation

The `payments-api` repository has code scanning with CodeQL enabled and running on every
pull request. The scans run, alerts appear, but nothing stops a developer from merging a
pull request that introduces a new high-severity alert. Last week a SQL injection finding
was merged because the author did not notice the code scanning annotation.

The security team wants code scanning to become a **merge gate**: a pull request that
introduces a new alert at or above a chosen severity must not be mergeable into the
default branch until the alert is resolved or dismissed with a reason.

Constraints:

- The build and test status checks already gate merges through a ruleset (see scenario 05).
- The team does not want to block on **every** alert, only new ones at a chosen severity
  and above, to avoid drowning developers in pre-existing findings.
- A small number of legacy alerts already exist on the default branch and should not block
  unrelated pull requests.

## Task

Recommend how to make code scanning a required check before merge, and how to tune it so
it gates on new high-severity findings without blocking on the existing backlog.

## Consider

- That code scanning surfaces a **pull request check** which can be made a **required
  status check** in branch protection or a ruleset, exactly like build and test checks.
- The dedicated **code scanning merge protection** via a **check run** and the
  **code scanning configuration** where you set the severity threshold for:
  - **Alerts** that cause the check to fail (for example, fail on Errors, or on High and
    above).
  - **Security alerts** specifically, which can have a separate, stricter threshold.
- The distinction between an alert that is **new in the pull request** versus an alert
  that already exists on the base branch, and how the pull request check focuses on what
  the change introduces.
- Resolving a blocking alert by **fixing the code**, or **dismissing** it with a reason
  (false positive, used in tests, won't fix) and who is allowed to dismiss.
- Sequencing: enable the check, set the threshold, add it to the ruleset's required status
  checks, run in Evaluate mode first if you want to preview impact, then enforce.
- The clean-up plan for the existing legacy alerts so they are triaged rather than ignored
  (link to your alert triage SLA).
- That requiring the check means the analysis must actually run and report on every pull
  request, so the workflow trigger and any matrix or language coverage must be correct.

## Deliverable

Write your recommendation to `answers/06-required-code-scanning.md`.

Describe the exact configuration: which check becomes required, the severity threshold you
choose and why, how you avoid blocking on the legacy backlog, and who can dismiss a
blocking alert. Compare against
[`policies/alert-triage-sla.md`](../policies/alert-triage-sla.md) and
[`policies/repository-security-baseline.md`](../policies/repository-security-baseline.md).
