# Labs index

This index ties each of the nine scenarios to the lab it represents, the GH-500 domain 4.0
area it exercises, the deliverable you produce, and the reference frameworks to check your
answer against.

Each "lab" here is a **decision exercise**, not a hands-on environment. You do not need a
GitHub Enterprise account or any special access. You fork the repository, read the scenario,
and write your recommendation into your own `answers/` folder.

## How a lab works

1. Read the scenario in [`../scenarios/`](../scenarios/).
2. Copy the suggested template from
   [`../answer-templates/`](../answer-templates/) into `answers/<scenario-id>.md`.
3. Work through the **Consider** checklist in the scenario and write your recommendation.
4. Check your answer against the listed framework in [`../policies/`](../policies/).

## Lab table

| # | Lab / scenario | Domain 4.0 area | Deliverable | Template | Check against |
| --- | --- | --- | --- | --- | --- |
| 01 | [Org security rollout](../scenarios/01-org-security-rollout.md) | Configure org-level security settings | `answers/01-org-security-rollout.md` | [rollout-plan-template](../answer-templates/rollout-plan-template.md) | [ghas-rollout-plan](../policies/ghas-rollout-plan.md), [worked example](../answer-templates/01-org-security-rollout-worked-example.md) |
| 02 | [Repository permissions review](../scenarios/02-repo-permissions-review.md) | Manage repository access and permissions | `answers/02-repo-permissions-review.md` | [access-review-template](../answer-templates/access-review-template.md) | [repository-security-baseline](../policies/repository-security-baseline.md) |
| 03 | [Team-based access](../scenarios/03-team-based-access.md) | Manage team-based access and code ownership | `answers/03-team-based-access.md` | [access-review-template](../answer-templates/access-review-template.md) | [repository-security-baseline](../policies/repository-security-baseline.md) |
| 04 | [Security manager role](../scenarios/04-security-manager-role.md) | Use the security manager role | `answers/04-security-manager-role.md` | [security-policy-template](../answer-templates/security-policy-template.md) | [org-security-baseline](../policies/org-security-baseline.md) |
| 05 | [Branch protection and rulesets](../scenarios/05-branch-protection-rulesets.md) | Protect branches with rulesets and branch protection | `answers/05-branch-protection-rulesets.md` | [security-policy-template](../answer-templates/security-policy-template.md) | [repository-security-baseline](../policies/repository-security-baseline.md) |
| 06 | [Required code scanning](../scenarios/06-required-code-scanning.md) | Require code scanning before merge | `answers/06-required-code-scanning.md` | [security-policy-template](../answer-templates/security-policy-template.md) | [alert-triage-sla](../policies/alert-triage-sla.md), [repository-security-baseline](../policies/repository-security-baseline.md) |
| 07 | [Secret protection policy](../scenarios/07-secret-protection-policy.md) | Enforce secret scanning and push protection | `answers/07-secret-protection-policy.md` | [security-policy-template](../answer-templates/security-policy-template.md) | [org-security-baseline](../policies/org-security-baseline.md), [alert-triage-sla](../policies/alert-triage-sla.md) |
| 08 | [Dependabot policy](../scenarios/08-dependabot-policy.md) | Configure Dependabot at org scale | `answers/08-dependabot-policy.md` | [security-policy-template](../answer-templates/security-policy-template.md) | [org-security-baseline](../policies/org-security-baseline.md), [alert-triage-sla](../policies/alert-triage-sla.md) |
| 09 | [Enterprise security dashboard](../scenarios/09-enterprise-security-dashboard.md) | Monitor security at scale | `answers/09-enterprise-security-dashboard.md` | [security-policy-template](../answer-templates/security-policy-template.md) | [alert-triage-sla](../policies/alert-triage-sla.md), [org-security-baseline](../policies/org-security-baseline.md) |

## Suggested order

Work the labs in order. They build a coherent picture: you roll GHAS out (01), right-size
access (02 to 04), enforce protection (05 to 08), then prove it all works from the dashboard
(09). The frameworks in [`../policies/`](../policies/) reappear across labs, so by the end
you will have applied each one several times.

## Going further

When you are comfortable with these decision labs, the hands-on sibling repositories under
[github.com/CertyPro](https://github.com/CertyPro) let you practise the technical work behind
the decisions: [ghas-secret-protection-lab](https://github.com/CertyPro/ghas-secret-protection-lab),
[ghas-codeql-lab](https://github.com/CertyPro/ghas-codeql-lab),
[ghas-supply-chain-security-lab](https://github.com/CertyPro/ghas-supply-chain-security-lab)
and [ghas-security-operations-scenarios](https://github.com/CertyPro/ghas-security-operations-scenarios).
