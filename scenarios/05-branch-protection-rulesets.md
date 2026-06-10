# Scenario 05 - Branch protection and rulesets

**Domain 4.0 area:** Protect branches with rulesets and branch protection
**Related labs:** Repository security baseline, org security baseline

## Situation

`contoso-engineering` protects its default branches inconsistently. Some repositories
use **classic branch protection rules**, configured by hand per repository. Others have
nothing at all. There is no organisation-wide standard, and when a new repository is
created it ships with no protection until someone remembers to add it.

The security team wants a single, consistent control that:

- Applies the same rules to the default branch of **every** repository, including
  repositories created in the future.
- Requires pull requests with at least one approving review before merge.
- Requires status checks to pass (build, tests and, later, code scanning).
- Blocks force pushes and branch deletion on the default branch.
- Can be **previewed** without immediately blocking anyone, then enforced.
- Allows a named **break-glass** team to bypass in a genuine incident, with that bypass
  recorded.

A few engineers are pushing back, worried that a new control will silently break their
existing classic branch protection rules.

## Task

Recommend whether to standardise on **organisation rulesets** or classic branch
protection, and design the ruleset that meets the requirements.

## Consider

- **Rulesets versus classic branch protection**:
  - Rulesets can be defined at the **organisation** level and target many repositories
    and branches at once with **fnmatch** patterns; classic protection is per repository.
  - Rulesets support **layering**: multiple rulesets can apply to the same branch and the
    most restrictive result wins. Classic rules do not layer in the same way.
  - Rulesets have an **Evaluate** (preview) enforcement status that reports what would
    happen without blocking, plus **Active** and **Disabled**. Classic protection has no
    dry-run mode.
  - Rulesets have explicit, auditable **bypass lists** (specific teams, roles or apps);
    classic protection uses "allow specified actors to bypass".
  - Classic branch protection and rulesets can coexist; rules combine, most restrictive
    wins.
- Targeting the **default branch** across the org using the `~DEFAULT_BRANCH` target or a
  branch name pattern.
- Which rules to include: require a pull request, required approvals, dismiss stale
  approvals, require status checks to pass, require branches to be up to date, block force
  pushes, restrict deletions, and (later) require code scanning results (see scenario 06).
- Using **Evaluate** mode first to surface what would break, reviewing the insights, then
  switching to **Active**.
- Defining a tightly scoped **bypass** list for the break-glass team and reviewing the
  ruleset history.

## Deliverable

Write your recommendation to `answers/05-branch-protection-rulesets.md`.

State clearly whether you would use an organisation ruleset, classic branch protection, or
both, and why. List the rules your ruleset enforces, the target it applies to, the bypass
list, and your rollout sequence using Evaluate then Active. Compare against
[`policies/repository-security-baseline.md`](../policies/repository-security-baseline.md).
