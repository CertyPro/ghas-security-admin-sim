# Worked example - Scenario 01, organisation security rollout

> This is a sample answer at the depth expected. Attempt the scenario yourself before
> reading it. Your answer does not have to match word for word, but it should be this
> concrete: named repository groups, named features per phase, explicit licence decisions
> and a communications plan.

**Author:** worked example
**Goal:** Enable GitHub Advanced Security across the 30-repository `contoso-engineering`
estate by end of quarter, protecting developer trust and spending licences only where
people actually commit.

## 1. Estate classification

| Group | Repos | Treatment |
| --- | --- | --- |
| Active product services | 8 (Node.js, Go, Python) | Full GHAS, these are the pilot and the priority |
| Internal tooling / libraries | 12 | Full GHAS, second wave |
| New / empty | 4 | Covered automatically by the new-repo default, no manual effort |
| Archived / read-only | 6 | Skipped. No active commits, so no committer licence is spent on them. Dependency graph and Dependabot alerts can stay on for awareness since they do not consume a GHAS seat |

## 2. Licence allocation

Code Security and Secret Protection are separate products and licensed by **active
committer**. The 8 services and 12 tooling repos hold the active committers, so seats go
there. The 6 archived repos get no seats. The 4 empty repos consume no seats until someone
commits, at which point the new-repo default applies.

Features used **before** spending seats where possible:

- Dependabot alerts and the dependency graph (no GHAS committer seat required) are turned on
  broadly first.
- On any public repositories, secret scanning push protection is available without a seat.

## 3. Preconditions (Phase 0)

- Create one **security configuration** holding the baseline (dependency graph, Dependabot
  alerts and security updates, code scanning, secret scanning, push protection). This is
  applied to repo groups and set as the new-repo default later.
- Put the three security engineers into a **security-team** team and grant it the **security
  manager** role, so they have org-wide alert visibility without being organisation owners.
- Agree the [alert triage SLA](../policies/alert-triage-sla.md) and name owners: maintainers
  for code scanning and Dependabot, the security team for secret scanning.
- Draft the developer communications for each phase.

## 4. Phases

### Phase 1 - Pilot, detection only (week 1 to 2)
- Repos: 3 of the 8 active services with the most engaged maintainers.
- Enable: dependency graph, Dependabot alerts and security updates, code scanning (CodeQL
  default setup), secret scanning.
- Detect or block: **detect only.** No push protection, no required checks yet.
- Comms before: a short note explaining alerts are now visible, that nothing is blocked yet,
  and how to read a code scanning annotation.
- Exit criteria: first alert wave triaged, noise level understood, maintainers comfortable.

### Phase 2 - Prevention on the pilot (week 3 to 4)
- Repos: the same 3 pilot services.
- Enable: **push protection** (announced first), and **code scanning as a required status
  check** added to the default-branch ruleset in **Evaluate** mode, then **Active**, set to
  fail only on **new High and above** findings so the existing backlog does not block
  unrelated pull requests.
- Comms before: warn that the next secret commit will be blocked at push, and explain the
  bypass-with-reason flow and how to dismiss a code scanning alert.
- Exit criteria: gates proven, developers know the bypass and dismissal flows.

### Phase 3 - Estate-wide detection (week 5 to 7)
- Repos: all 8 services and all 12 tooling repos.
- Apply the **security configuration** to all of them, and set it as the **default for new
  repositories** so the 4 empty repos and any future repos inherit the baseline.
- Backfill secret scanning across the estate. Any historical secret found is **rotated and
  revoked**, not merely dismissed, because it is already exposed in history.
- Comms before: estate-wide note that detection is now on everywhere.

### Phase 4 - Estate-wide prevention (week 8 to 10)
- Repos: all 8 services and the 12 tooling repos.
- Roll push protection and required code scanning to the rest, and apply the organisation
  **ruleset** to the default branch of every repository (Evaluate, then Active), with a
  tightly scoped break-glass bypass team.

### Phase 5 - Operate (ongoing)
- Run the monthly **security overview** report. Use the **coverage / enablement** view to
  prove every active repo has the baseline and to catch new gaps.
- Review push protection bypass events and remediation times against the SLA.

## 5. New-repository default

The security configuration is set as the organisation **default for new repositories**, so
the 4 empty repos and any future repository inherit dependency graph, Dependabot alerts and
security updates, code scanning, secret scanning and push protection automatically, with no
manual step.

## 6. Blocking controls

Push protection and required code scanning are only switched on **after** detection has run
and developers have been warned, and rulesets always go through **Evaluate** before
**Active** so the team can see what would break first.

## 7. Historical findings

Code scanning and Dependabot backlogs are triaged against the SLA, gating only on **new**
findings so the backlog does not block unrelated work. Historical **secrets are rotated and
revoked**; dismissing the alert alone would leave a live, exposed credential.

## 8. Measuring success

The **security overview** coverage / enablement view confirms every active repository has the
baseline (target: 100% of the 20 active and tooling repos, plus all future repos by
default). The dashboard and alerts views track open-alert trends and mean time to
remediation against the SLA for the monthly report.

## Why this answer scores well

- Treats Code Security and Secret Protection as **separate products**.
- **Detects before it blocks**, protecting developer trust.
- Spends licences only where there are **active committers**; skips archived repos.
- Sets the **new-repo default** so coverage does not drift.
- Uses **Evaluate** mode and a **security configuration**, both real GitHub features.
- Rotates historical secrets rather than dismissing them.
- Closes the loop with the **security overview** coverage view and the triage SLA.
