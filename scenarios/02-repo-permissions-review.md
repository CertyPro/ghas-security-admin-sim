# Scenario 02 - Repository permissions review

**Domain 4.0 area:** Manage repository access and permissions
**Related labs:** Repository security baseline, access review template

## Situation

A quarterly access review of the `payments-api` repository has landed on your desk.
It is a high-value service that handles card data, so it is in scope for PCI DSS.
The current direct collaborator and team list looks like this:

| Principal | Type | Current access |
| --- | --- | --- |
| `alice-dev` | User | Admin |
| `bob-contractor` | User (external) | Write |
| `carol-sre` | User | Maintain |
| `team: payments-engineers` (9 people) | Team | Write |
| `team: qa` (5 people) | Team | Write |
| `team: interns` (3 people) | Team | Admin |
| `dana-ml` | User | Write |
| `eve-auditor` | User | Read |
| `frank-leaver` | User | Write |

You learn the following during the review:

- `alice-dev` is a senior engineer but is not a repository or org administrator and has
  never needed to change repository settings.
- `bob-contractor` finished their engagement two weeks ago.
- `carol-sre` manages releases and CI but does not need to delete the repo or manage
  security settings.
- The `qa` team only files and triages issues; they do not push code.
- The `interns` team was given Admin "to make onboarding easier".
- `dana-ml` has not committed in eight months and is on another project now.
- `eve-auditor` needs to view code and security alerts but must never write.
- `frank-leaver` left the company last month.

## Task

Recommend a corrected permission set for `payments-api` that applies least privilege,
and explain what each chosen permission level grants.

## Consider

- The five repository roles and what each adds over the one below it:
  - **Read** - clone and pull, open issues and pull requests, view alerts when granted.
  - **Triage** - manage issues and pull requests without write access to code.
  - **Write** - push to non-protected branches, manage some repository content.
  - **Maintain** - manage the repository without access to destructive or sensitive
    settings.
  - **Admin** - full control including settings, security configuration and deletion.
- Why **Admin should be rare**, and the blast radius of admin on a repository in PCI
  scope.
- The difference between **direct collaborator** access and **team** access, and why
  team-based access is easier to review and revoke.
- **External collaborators** and offboarding (`bob-contractor`).
- Dormant accounts and leavers (`dana-ml`, `frank-leaver`) and what happens to their
  access when they leave the org.
- Whether an auditor needs Read or a custom repository role, and how Read interacts with
  viewing **security alerts**.
- Whether security alert visibility should come from a repository role at all, or from
  the **security manager role** at the org level (see scenario 04).

## Deliverable

Write your recommendation to `answers/02-repo-permissions-review.md`.

Use [`answer-templates/access-review-template.md`](../answer-templates/access-review-template.md).
Produce a corrected table with the new access level for every principal, a one-line
justification for each change, and a short note on how you would prevent the
over-provisioning from recurring. Compare against
[`policies/repository-security-baseline.md`](../policies/repository-security-baseline.md).
