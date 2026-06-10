# Security policy / configuration decision - <topic>

> Copy this file into your `answers/` folder and rename it to the scenario id, for example
> `answers/04-security-manager-role.md`. Fill in every section that applies; if a section
> does not apply, say so and why.

**Author:** <your name>
**Date:** <date>
**Decision in one sentence:** <what you are recommending>

## 1. Problem

Restate the situation in your own words and name the risk being addressed.

## 2. Recommendation

State your recommended configuration or policy clearly and unambiguously. If the scenario
asks you to choose between options (for example rulesets versus classic branch protection),
state the choice and the reason here.

## 3. What it grants / enforces

List exactly what your recommendation allows or enforces. Be specific about scope (org level
versus repository level, default branch versus all branches, new repos versus existing).

## 4. What it deliberately does not do

The exam often tests the boundaries. List what your chosen control or role does **not**
grant or enforce, so it is clear you understand the limits (for example, the security manager
role does not grant organisation owner or write access to code).

## 5. Configuration detail

Where relevant, include the concrete settings, thresholds, patterns or sample files:

- Org security configuration toggles, or
- Ruleset target, rules, enforcement status and bypass list, or
- Code scanning severity threshold and required check, or
- `dependabot.yml` or `CODEOWNERS` content.

```yaml
# paste any sample configuration here
```

## 6. Rollout and safeguards

How you introduce the change without breaking everyone at once: Evaluate mode, pilot,
communications, bypass / dismissal flow, who is allowed to bypass.

## 7. How you verify and monitor

How you confirm it is working and keep it working: security overview view, coverage /
enablement check, audit of bypass events, triage SLA.

## 8. Edge cases

One or two situations where your recommendation would not apply or would need a different
approach.
