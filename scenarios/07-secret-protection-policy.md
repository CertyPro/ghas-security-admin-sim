# Scenario 07 - Organisation secret protection policy

**Domain 4.0 area:** Enforce secret scanning and push protection
**Related labs:** Org security baseline, alert triage SLA

## Situation

`contoso-engineering` has had two incidents in the last quarter where a cloud access key
was committed to a repository and had to be rotated under pressure. Both keys were live in
git history for days before anyone noticed. Leadership wants this to stop.

You have **Secret Protection** licensed (the product that includes secret scanning and
push protection). Nothing is enabled yet at the organisation level. The developer
population is large and you cannot personally enable settings repository by repository.

You need an organisation-wide policy that:

- Turns on **secret scanning** for all current and future repositories.
- Turns on **push protection** so that commits containing a recognised secret are blocked
  at push time, before the secret ever reaches the server.
- Provides a controlled, audited way for a developer to **bypass** push protection in the
  rare legitimate case (for example, a test fixture that looks like a secret).
- Surfaces and triages the **historical** secrets already sitting in repositories.

## Task

Recommend an organisation-level secret protection policy and rollout, balancing strong
prevention with not bringing development to a halt on day one.

## Consider

- Enabling secret scanning and push protection through an **organisation security
  configuration** and setting it as the **default for new repositories** so coverage does
  not drift.
- The difference between **secret scanning** (detects secrets already committed and raises
  alerts) and **push protection** (blocks the push before the secret lands).
- The **push protection bypass** flow: when a developer is blocked they must choose a
  reason (it's used in tests, it's a false positive, I'll fix it later). Bypasses are
  logged, and you can restrict who is allowed to bypass and require a reason.
- **Bypass privileges**: limiting bypass to specific roles or teams rather than everyone,
  and reviewing bypass events.
- Handling the **backlog** of historical secrets: secret scanning will raise alerts on
  existing exposed secrets; these must be **rotated and revoked**, not just dismissed,
  because the secret is already exposed in history.
- **Validity checks** and partner notifications: for supported providers, GitHub can check
  whether a detected secret is still active and notify the provider.
- **Custom patterns** for organisation-specific secret formats that the default detectors
  do not cover.
- Communications: warning developers before push protection goes live so the first block
  is expected, not a surprise.

## Deliverable

Write your recommendation to `answers/07-secret-protection-policy.md`.

Produce a policy that states: what is enabled org-wide and as the new-repo default, the
push protection bypass rules and who may bypass, the rotation-first plan for historical
secrets, and the rollout communication. Compare against
[`policies/org-security-baseline.md`](../policies/org-security-baseline.md) and
[`policies/alert-triage-sla.md`](../policies/alert-triage-sla.md).
