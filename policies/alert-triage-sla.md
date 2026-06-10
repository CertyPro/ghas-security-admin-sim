# Alert triage SLA (framework)

A reusable framework for how quickly security alerts are reviewed and resolved, and by
whom. Adapt the target times to your own risk appetite. This is a framework, not a
substitute for the current [GitHub documentation](https://docs.github.com).

## Why an SLA exists

Enabling GitHub Advanced Security creates alerts. Without an agreed SLA and named owners,
alerts pile up, the security overview turns red, and developers stop trusting the signal.
The SLA must exist **before** you turn detection on at scale.

## Ownership

| Alert source | First responder | Escalation |
| --- | --- | --- |
| Code scanning | Repository maintainers | Security team |
| Secret scanning | Security team (secrets are sensitive) | Incident response |
| Dependabot | Repository maintainers | Platform / security team |

The **security team** (holding the security manager role) has org-wide visibility through
the security overview and chases overdue alerts.

## Target response times

Times are from when the alert is raised to acknowledgement, and from acknowledgement to
resolution. Tune to your context.

| Severity / type | Acknowledge within | Resolve or mitigate within |
| --- | --- | --- |
| Secret scanning (any) | [4 hours] | [24 hours] - rotate and revoke |
| Code scanning, Critical | [1 business day] | [3 business days] |
| Code scanning, High | [2 business days] | [10 business days] |
| Code scanning, Medium / Low | [5 business days] | Next planned work |
| Dependabot, Critical / High | [2 business days] | [10 business days] |
| Dependabot, Medium / Low | [5 business days] | Next planned work |

## Resolution paths

- **Fix the code or bump the dependency.** The default path.
- **Dismiss with a reason** (false positive, used in tests, won't fix) where genuinely not
  exploitable. Dismissals are auditable and should be reviewed.
- **Secrets are different.** A detected secret that was committed is already exposed.
  **Rotate and revoke it**, do not merely dismiss the alert. Removing it from history does
  not undo the exposure.

## Push protection bypasses

- Bypasses are logged. Each bypass requires a reason.
- The security team reviews bypass events [weekly] to confirm none introduced a live
  secret.

## Measuring

- Track **mean time to remediation** per source and severity in the
  [security overview](../scenarios/09-enterprise-security-dashboard.md).
- Report monthly: open alert counts, trend, worst-offender repositories, and percentage of
  alerts resolved within SLA.
- Use the **coverage / enablement** view to confirm new repositories are protected, so new
  gaps do not silently appear.
