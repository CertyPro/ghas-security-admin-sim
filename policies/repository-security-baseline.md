# Repository security baseline

A reusable reference framework for the security configuration of an individual repository,
inheriting from the [organisation security baseline](org-security-baseline.md). Adapt the
values in square brackets. This is a framework, not a substitute for the current
[GitHub documentation](https://docs.github.com).

## 1. Access (least privilege)

Grant the lowest role that lets a person do their job. The five repository roles, lowest to
highest:

| Role | Grants (in addition to the role below) | Typical holder |
| --- | --- | --- |
| **Read** | Clone, pull, open issues and pull requests, view alerts when shared | Auditors, wider org members |
| **Triage** | Manage issues and pull requests without code write | QA, project managers |
| **Write** | Push to non-protected branches, manage content | Day-to-day contributors |
| **Maintain** | Manage the repository without sensitive or destructive settings | Release managers, leads |
| **Admin** | Full control: settings, security config, deletion, transfer | Repo owners only, kept rare |

Rules of thumb:

- **Admin is rare.** Most engineers need Write or Maintain, not Admin.
- Prefer **team** grants over direct collaborators so access is reviewable and revocable.
- Give **auditors Read**, not Write; share security alerts with them explicitly or use the
  org security manager role.
- Remove **external collaborators** and **leavers** promptly; do not leave dormant write
  access in place.

## 2. Code ownership and review

- A `CODEOWNERS` file (in `.github/`, repo root or `docs/`) maps sensitive paths to the
  **teams** that must review them. Use team handles (`@org/team`), which must have at least
  Write access to be assignable as reviewers.
- Remember **the last matching pattern wins** in `CODEOWNERS`.
- Pair `CODEOWNERS` with **Require review from Code Owners** in the branch ruleset so
  ownership is enforced, not advisory.
- Keep low-risk paths (for example `/docs`) unowned or broadly owned so they stay fast.

## 3. Branch protection (via ruleset)

The default branch is protected by the organisation ruleset (see the org baseline). At
repository level, confirm:

- Require a pull request with at least [1] approving review.
- Dismiss stale approvals on new commits.
- Require status checks: build, tests, and **code scanning results** where the repo has
  code scanning.
- Block force pushes; restrict deletion of the default branch.

## 4. GHAS features

Inherited from the org security configuration. Confirm for this repository:

- Dependency graph and Dependabot alerts on.
- Dependabot security updates on; `.github/dependabot.yml` present for version updates.
- Code scanning running on every pull request, with the correct languages covered.
- Secret scanning and push protection on.
- Code scanning configured as a **required check** at the chosen severity threshold for
  repositories in scope (see [scenario 06](../scenarios/06-required-code-scanning.md)).

## 5. Hygiene

- A `SECURITY.md` describing how to report a vulnerability.
- Alerts triaged against the [alert triage SLA](alert-triage-sla.md).
- Archived repositories: decide deliberately whether GHAS adds value before consuming a
  licence on them.
