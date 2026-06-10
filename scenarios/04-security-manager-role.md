# Scenario 04 - The security manager role

**Domain 4.0 area:** Use the security manager role
**Related labs:** Org security baseline, access review template

## Situation

`contoso-engineering` has a small security team of three people. Today, to let them
view and manage security alerts across all repositories, an over-cautious predecessor
made all three **organisation owners**. The security team can now do far more than they
need: invite and remove members, change billing, delete repositories and transfer
ownership. The audit team has flagged this as a least-privilege violation.

The security team's actual job is to:

- See every code scanning, secret scanning and Dependabot alert across all
  repositories.
- Configure organisation-level security settings and security configurations.
- Dismiss or triage alerts and set the security policy.
- View, but not necessarily push to, the code in any repository.

They explicitly do **not** need to manage members, billing, or repository creation and
deletion.

## Task

Recommend how to give the security team exactly the access they need, and explain what
the **security manager** role grants and what it deliberately does not.

## Consider

- That **security manager** is a role you assign to a **team** at the organisation
  level, not to individual users. You put the security team members into a team, then
  grant that team the security manager role.
- What the role **grants**:
  - Read access to **all** repositories in the organisation.
  - Write access to security alerts and the ability to view, dismiss and manage them.
  - The ability to configure organisation-level security settings, security
    configurations, code scanning, secret scanning and Dependabot.
- What the role **does not grant**:
  - It does not make the holder an organisation owner.
  - It does not grant the ability to manage members, teams' membership, billing, or to
    create, delete or transfer repositories.
  - It does not grant write access to repository code (only Read to the code, Write to
    the security alerts).
- Why this is a better fit than organisation owner for a security function, and how it
  reduces blast radius.
- The relationship to **custom organisation roles**, which can be used for finer-grained
  permissions when the built-in security manager role is too broad or too narrow.
- How you would migrate: create the team, assign the role, verify access, then remove the
  three people from the owners group.

## Deliverable

Write your recommendation to `answers/04-security-manager-role.md`.

State the exact steps to move the security team off organisation owner and onto the
security manager role, list three things the role lets them do and three things it does
not, and note one situation where you would still need an organisation owner instead.
Compare against [`policies/org-security-baseline.md`](../policies/org-security-baseline.md).
