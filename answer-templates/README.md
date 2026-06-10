# Answer templates

These templates give your answers a consistent structure and make sure you cover the
points the exam tests. They are meant to be copied into your own `answers/` folder in your
fork.

## How to use

1. After you fork the repository, create an `answers/` folder at the root. It is
   git-ignored in this repository so you start with a clean slate.
2. For the scenario you are working on, copy the most relevant template into `answers/` and
   rename it to match the scenario id, for example:

   - Scenario 01 -> `answers/01-org-security-rollout.md` (use the rollout plan template)
   - Scenario 02 -> `answers/02-repo-permissions-review.md` (use the access review template)
   - Scenario 04 -> `answers/04-security-manager-role.md` (use the security policy template)

3. Fill in every section. Where a section does not apply, say so and explain why rather
   than deleting it.
4. Compare your finished answer against the matching framework in
   [`../policies/`](../policies/) and, for scenario 01, against the worked example below.

## Which template for which scenario

| Scenario | Suggested template |
| --- | --- |
| 01 Org security rollout | [rollout-plan-template.md](rollout-plan-template.md) |
| 02 Repository permissions review | [access-review-template.md](access-review-template.md) |
| 03 Team-based access | [access-review-template.md](access-review-template.md) |
| 04 Security manager role | [security-policy-template.md](security-policy-template.md) |
| 05 Branch protection and rulesets | [security-policy-template.md](security-policy-template.md) |
| 06 Required code scanning | [security-policy-template.md](security-policy-template.md) |
| 07 Secret protection policy | [security-policy-template.md](security-policy-template.md) |
| 08 Dependabot policy | [security-policy-template.md](security-policy-template.md) |
| 09 Enterprise security dashboard | [security-policy-template.md](security-policy-template.md) |

## Worked example

See [01-org-security-rollout-worked-example.md](01-org-security-rollout-worked-example.md)
for a fully written answer to scenario 01. It shows the depth expected: concrete phases,
named repository groups, licence decisions and a communications plan. Your own answers do
not have to match it word for word, but they should reach a similar level of specificity.

## A reminder

There is no automated grading. The learning happens when you reason through the decision
yourself first, then check it against the frameworks. Reading the worked example before
attempting scenario 01 yourself defeats the point.
