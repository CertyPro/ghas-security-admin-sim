# Scenario 03 - Team-based access and code ownership

**Domain 4.0 area:** Manage team-based access and code ownership
**Related labs:** Repository security baseline, access review template

## Situation

The `contoso-platform` organisation has grown to four product squads, a shared
platform team and a security team. Access is currently a mess of direct collaborators
added one at a time, and nobody is sure who can approve changes to sensitive areas of
the monorepo `core-platform`.

The monorepo has these directories that matter for review:

```
/services/billing      - owned by the Billing squad, PCI in scope
/services/identity     - authentication and authorisation
/infra/terraform       - cloud infrastructure as code
/.github/workflows     - CI/CD pipeline definitions
/docs                  - documentation, low risk
```

Leadership wants:

- Access granted to **teams**, not individuals, so joiners and leavers are handled by
  team membership.
- Specific people to be **required reviewers** for changes to billing, identity, infra
  and CI/CD, regardless of who opens the pull request.
- The security team to be automatically asked to review any change to authentication
  code and to the CI/CD workflows.
- Documentation changes to stay fast and not require a heavyweight review.

## Task

Design the team structure and a `CODEOWNERS` file that delivers required, targeted
review for the sensitive paths while keeping low-risk paths fast.

## Consider

- Granting repository access through **teams** rather than direct collaborators, and how
  **nested teams** inherit parent permissions.
- The maintainer versus member distinction inside a team, and who can change team
  membership.
- How `CODEOWNERS` works: location (`.github/CODEOWNERS`, repo root, or `docs/`),
  pattern matching, **the last matching pattern wins**, and using team handles
  (`@org/team-name`) rather than usernames.
- Tying `CODEOWNERS` to branch protection or a ruleset with **Require review from Code
  Owners** so the ownership is actually enforced rather than advisory.
- Why a team handle in `CODEOWNERS` must have at least **write** access to the repo for
  the requested review to be assignable.
- Keeping `/docs` out of `CODEOWNERS` (or pointing it at a broad team) so documentation
  changes are not gated.
- The interaction with **required approving reviews** and dismissing stale approvals.

## Deliverable

Write your recommendation to `answers/03-team-based-access.md`.

Include: a proposed team list with their repository access levels, a complete
`CODEOWNERS` file for `core-platform`, and a short explanation of how branch protection
or a ruleset turns `CODEOWNERS` into an enforced gate. Compare your team and code
ownership design against
[`policies/repository-security-baseline.md`](../policies/repository-security-baseline.md).
