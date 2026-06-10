# ghas-security-admin-sim

Scenario-based practice for the **GitHub Advanced Security (GH-500)** exam domain
**4.0 Security administration and permissions** (15% of the exam), and the newer
**Domain 6 - Security Administration**.

Part of [Certy](https://certy.pro) - practical, hands-on certification preparation.
This repository belongs to the [CertyPro](https://github.com/CertyPro) org and pairs with
[certy-ghas-course-content](https://github.com/CertyPro/certy-ghas-course-content).

## Why this repository exists

Most learners preparing for GH-500 do not have access to a GitHub Enterprise account
with GitHub Advanced Security (GHAS) enabled, an organisation owner role, or the
ability to change org-wide security policy. That makes the **Security administration
and permissions** domain hard to practise in a real environment.

This repository takes a **decision and scenario based** approach instead. You do not
need any special access. You fork the repository, read a realistic situation, then
write your recommendation as a Markdown file in your own `answers/` folder. Each
scenario maps directly to one or more skills the exam tests.

## How to use it

1. **Fork** this repository to your own account.
2. **Read** a scenario in [`scenarios/`](scenarios/).
3. **Create** an `answers/` folder in your fork (it is git-ignored here so you start clean).
4. **Write** your recommendation as `answers/<scenario-id>.md`, for example
   `answers/01-org-security-rollout.md`. Use the templates in
   [`answer-templates/`](answer-templates/) to structure your response.
5. **Compare** your answer against the reusable reference frameworks in
   [`policies/`](policies/) and the worked example in
   [`answer-templates/01-org-security-rollout-worked-example.md`](answer-templates/01-org-security-rollout-worked-example.md).

There is no automated grading. The value is in reasoning through the decision the way
a security administrator would, then checking your reasoning against the frameworks.

## Domain 4.0 mapping

The GH-500 objective domain **4.0 Security administration and permissions** covers the
following skills. Each row points to the scenarios that exercise it.

| Objective area | What it tests | Scenarios |
| --- | --- | --- |
| Configure organisation-level security settings | Enabling GHAS features across many repos, default settings for new repos | 01, 07, 08 |
| Manage repository access and permissions | Read, triage, write, maintain, admin roles; least privilege | 02 |
| Manage team-based access and code ownership | Teams, nested teams, CODEOWNERS, required reviewers | 03 |
| Use the security manager role | What the role can and cannot do, when to assign it | 04 |
| Protect branches with rulesets and branch protection | Rulesets versus classic branch protection, required status checks | 05, 06 |
| Require code scanning before merge | Code scanning as a required status check, merge gating | 06 |
| Enforce secret scanning and push protection | Org-level secret protection policy, push protection, bypass controls | 07 |
| Configure Dependabot at org scale | Dependabot alerts, security updates, version updates defaults | 08 |
| Monitor security at scale | Security overview, alert trends, coverage and enablement views | 09 |

## The 9 scenarios

| # | Scenario | Focus |
| --- | --- | --- |
| 01 | [Org security rollout](scenarios/01-org-security-rollout.md) | Roll GHAS out to 30 repositories with sensible sequencing |
| 02 | [Repository permissions review](scenarios/02-repo-permissions-review.md) | Right-size read / triage / write / maintain / admin against least privilege |
| 03 | [Team-based access](scenarios/03-team-based-access.md) | Teams, nested teams and CODEOWNERS for review and access |
| 04 | [Security manager role](scenarios/04-security-manager-role.md) | What the security manager role can and cannot do |
| 05 | [Branch protection and rulesets](scenarios/05-branch-protection-rulesets.md) | Rulesets versus classic branch protection |
| 06 | [Required code scanning](scenarios/06-required-code-scanning.md) | Require code scanning results before a merge |
| 07 | [Secret protection policy](scenarios/07-secret-protection-policy.md) | Org-wide secret scanning and push protection enforcement |
| 08 | [Dependabot policy](scenarios/08-dependabot-policy.md) | Org Dependabot alerts and security updates defaults |
| 09 | [Enterprise security dashboard](scenarios/09-enterprise-security-dashboard.md) | Security overview, alert trends and coverage |

## Reference material in this repository

- [`policies/`](policies/) - reusable reference frameworks you can adapt for real work:
  an org security baseline, a repository security baseline, a GHAS rollout plan and an
  alert triage SLA.
- [`answer-templates/`](answer-templates/) - templates to copy into your `answers/`
  folder, plus a fully worked example for scenario 01.
- [`labs/README.md`](labs/README.md) - an index tying each scenario to its deliverable.

## Related repositories

All under [github.com/CertyPro](https://github.com/CertyPro):

- [certy-ghas-course-content](https://github.com/CertyPro/certy-ghas-course-content) - the course notes behind these scenarios
- [ghas-vulnerable-app-lab](https://github.com/CertyPro/ghas-vulnerable-app-lab)
- [ghas-secret-protection-lab](https://github.com/CertyPro/ghas-secret-protection-lab)
- [ghas-codeql-lab](https://github.com/CertyPro/ghas-codeql-lab)
- [ghas-supply-chain-security-lab](https://github.com/CertyPro/ghas-supply-chain-security-lab)
- [ghas-security-operations-scenarios](https://github.com/CertyPro/ghas-security-operations-scenarios)
- [ghas-remediation-playbook](https://github.com/CertyPro/ghas-remediation-playbook)

## A note on accuracy

The scenarios describe real GitHub Advanced Security behaviour as of mid 2026:
the security manager role, organisation rulesets, required status checks for code
scanning, organisation-level secret scanning and push protection, Dependabot
defaults and the security overview dashboard. GitHub evolves quickly, so always
confirm exact menu paths against the current
[GitHub documentation](https://docs.github.com) before relying on them in production.

## Licence

See [LICENSE](LICENSE). Content is provided for educational use.
