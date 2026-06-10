# GHAS rollout plan (framework)

A reusable phased plan for rolling GitHub Advanced Security out across an organisation
without flooding developers with alerts or breaking pull requests on day one. Adapt to your
own estate. This is a framework, not a substitute for the current
[GitHub documentation](https://docs.github.com).

## Principles

1. **Separate the two products.** Code Security (code scanning, Dependabot, supply chain)
   and Secret Protection (secret scanning, push protection) are licensed and enabled
   separately. Plan each independently.
2. **Pilot before estate-wide.** Prove the workflow on a few willing repositories first.
3. **Detect before you block.** Turn on detection (alerts, secret scanning) and let people
   see findings before you turn on anything that blocks a push or a merge.
4. **Set the new-repository default early** so coverage does not drift as repos are created.
5. **Have triage capacity before you create alerts.** Agree the
   [triage SLA](alert-triage-sla.md) and owners first.
6. **Communicate before every phase** so the first block is expected.

## Classify the estate first

| Group | Treatment |
| --- | --- |
| Active product services | Full GHAS, first to pilot, gated merges |
| Internal tooling and libraries | Full GHAS, second wave |
| New / empty repositories | Covered automatically by the new-repo default |
| Archived / read-only | Usually skip; do not waste a licence unless there is a reason |

## Phased sequence

### Phase 0 - Prepare
- Confirm licence counts for Code Security and Secret Protection.
- Create the **security configuration** that will become the org default.
- Stand up the security team on the **security manager** role.
- Agree the triage SLA and name the owners.

### Phase 1 - Pilot (detection only)
- Pick [2 to 3] active services with engaged maintainers.
- Enable Dependabot alerts, dependency graph, code scanning and secret scanning.
- Do **not** enable push protection or required checks yet.
- Triage the first wave of alerts; learn what is noise.

### Phase 2 - Prevention on the pilot
- Turn on **push protection** on the pilot repos (warn developers first).
- Add **code scanning as a required status check** in a ruleset, in **Evaluate** mode, then
  **Active**, at a severity threshold that gates new high findings only.
- Confirm the gates work and developers understand the bypass and dismissal flows.

### Phase 3 - Estate-wide detection
- Apply the security configuration to all active and tooling repositories.
- Set the configuration as the **default for new repositories**.
- Backfill secret scanning; rotate any historical secrets found (rotate, do not just
  dismiss).

### Phase 4 - Estate-wide prevention
- Roll push protection and required code scanning to the remaining active repositories.
- Apply the organisation **ruleset** to the default branch of all repositories (Evaluate,
  then Active).

### Phase 5 - Operate
- Run the monthly **security overview** report; close enablement gaps.
- Review bypass events and remediation times against the SLA.

## Licence efficiency

- Spend committer licences on repositories people actually commit to.
- Use features that do **not** consume GHAS seats where available (for example Dependabot
  alerts, and secret scanning push protection on public repositories) before spending
  seats.
- Do not enable paid features on archived repositories without a clear reason.
