# Organisation security baseline

A reusable reference framework for the organisation-level security posture of a GitHub
Enterprise Cloud organisation with GitHub Advanced Security. Adapt the values in square
brackets to your own organisation. This is a framework, not a substitute for the current
[GitHub documentation](https://docs.github.com).

## 1. Roles and access

- **Organisation owners** are kept to the minimum number of people (target: [2 to 4]).
  Owner is reserved for managing members, billing, repositories and org settings.
- The **security team** is granted the **security manager** role via a dedicated team,
  never organisation owner. The security manager role gives read access to all repos,
  write access to security alerts, and the ability to configure org security settings,
  without member, billing or repository management rights.
- **Custom organisation roles** are used where the built-in roles are too broad or too
  narrow.
- Access is granted through **teams**, not direct collaborators, so joiners and leavers
  are handled by team membership.
- **Base permission** for the organisation is set to **Read** (or None for the most
  sensitive orgs), never Write, so new members do not inherit broad write access.
- **External collaborators** are reviewed every quarter and removed when an engagement
  ends.

## 2. Authentication and identity

- **Two-factor authentication is required** for all members of the organisation.
- SAML single sign-on (or an equivalent identity provider) is enforced where available,
  with SCIM provisioning so leavers are deprovisioned automatically.
- Personal access tokens and SSH keys are governed by org policy; fine-grained PATs are
  preferred over classic tokens.

## 3. GitHub Advanced Security features (org defaults)

These are set as the **default for new repositories** through an organisation security
configuration, so coverage does not drift:

| Feature | Default | Notes |
| --- | --- | --- |
| Dependency graph | Enabled | Prerequisite for Dependabot alerts |
| Dependabot alerts | Enabled | Known-vulnerability notifications |
| Dependabot security updates | Enabled | Auto pull requests for fixes |
| Code scanning (CodeQL default setup) | Enabled on supported repos | Per-language coverage verified |
| Secret scanning | Enabled | Detects committed secrets |
| Push protection | Enabled | Blocks secrets at push time |
| Secret scanning validity checks | Enabled | Confirms whether a secret is live |

A **security configuration** is created once and applied to all repositories and to the
new-repository default so every repository inherits the baseline.

## 4. Branch and merge protection

- An **organisation ruleset** targets the **default branch** (`~DEFAULT_BRANCH`) of all
  repositories and enforces:
  - Require a pull request before merging, with at least [1] approving review.
  - Dismiss stale approvals when new commits are pushed.
  - Require status checks to pass (build, tests, and code scanning where applicable).
  - Require branches to be up to date before merging.
  - Block force pushes and restrict branch deletion.
- A tightly scoped **break-glass** team is the only bypass actor, and bypass events are
  reviewed.
- New rulesets are introduced in **Evaluate** mode first, then switched to **Active**.

## 5. Monitoring

- The **security overview** at the organisation (or enterprise) level is the single source
  of truth for open alerts, trends and **coverage / enablement**.
- A monthly report is produced from the security overview, not by hand.
- Mean time to remediation is tracked against the
  [alert triage SLA](alert-triage-sla.md).

## 6. Review cadence

- Quarterly access review of owners, security managers, external collaborators and admins.
- Quarterly review of security configuration coverage to find enablement gaps.
- Annual review of this baseline against current GitHub capabilities.
