# Access review - <repository or organisation name>

> Copy this file into your `answers/` folder and rename it to the scenario id, for example
> `answers/02-repo-permissions-review.md`. Fill in every section.

**Reviewer:** <your name>
**Date:** <date>
**Scope:** <repository or org being reviewed>
**Principle applied:** least privilege - grant the lowest role that lets each principal do
their job.

## 1. Current state summary

Briefly describe what you found, for example over-provisioned admins, leavers still with
access, direct collaborators that should be team grants.

## 2. Corrected access table

| Principal | Type | Current access | New access | Justification |
| --- | --- | --- | --- | --- |
| `example-user` | User | Admin | Maintain | Manages releases, does not need settings or deletion |
| ... | ... | ... | ... | ... |

For each row, the justification should name the **specific tasks** the role enables and why
a lower role is insufficient or a higher role is excessive.

## 3. Removals

List principals removed entirely and why (leavers, finished contractors, dormant accounts).

| Principal | Reason for removal |
| --- | --- |
| ... | ... |

## 4. Role rationale

In a sentence or two each, state what these roles grant so it is clear you chose
deliberately:

- **Read:** ...
- **Triage:** ...
- **Write:** ...
- **Maintain:** ...
- **Admin:** ...

## 5. Team versus direct access

Explain where you replaced direct collaborator grants with **team** grants and why this is
easier to review and revoke.

## 6. Code ownership (if applicable)

If the scenario involves required review, include your proposed `CODEOWNERS` entries and
note that the owning teams need at least Write access to be assignable as reviewers, and
that the last matching pattern wins.

## 7. Preventing recurrence

How will you stop the over-provisioning happening again? For example: base permission set
to Read, access through teams, quarterly reviews, SCIM deprovisioning, security manager role
for auditors instead of repository roles.
