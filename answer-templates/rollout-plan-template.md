# GHAS rollout plan - <organisation name>

> Copy this file into your `answers/` folder and rename it, for example
> `answers/01-org-security-rollout.md`. Fill in every section.

**Author:** <your name>
**Date:** <date>
**Goal:** <one sentence, for example: enable GHAS across all active repositories this
quarter without flooding developers or breaking pull requests>

## 1. Estate classification

Group the repositories so each group can be treated differently.

| Group | Repos (count) | Treatment |
| --- | --- | --- |
| Active product services | ... | Full GHAS, pilot first |
| Internal tooling / libraries | ... | Full GHAS, second wave |
| New / empty | ... | Covered by new-repo default |
| Archived / read-only | ... | Skip / decide deliberately |

## 2. Licence allocation

State how many Code Security and Secret Protection seats you have and how you spend them.
Note which features you can enable **without** consuming a seat and use those first.

## 3. Preconditions

- [ ] Security configuration created
- [ ] Security team on the security manager role
- [ ] Triage SLA agreed and owners named
- [ ] Communications plan ready

## 4. Phases

For each phase, state: which repos, which feature, whether it detects or blocks, and the
communication that precedes it.

### Phase 1 - <name>
- Repos: ...
- Features enabled: ...
- Detect or block: ...
- Comms before: ...

### Phase 2 - <name>
...

### Phase 3 - <name>
...

(Add more phases as needed. At least three.)

## 5. New-repository default

State exactly what new repositories inherit and how (security configuration set as the org
default).

## 6. Blocking controls

When and how you turn on push protection and required code scanning, and your use of
**Evaluate** mode before **Active** for rulesets.

## 7. Historical findings

How you handle the backlog of existing alerts and, critically, that historical **secrets are
rotated and revoked**, not just dismissed.

## 8. Measuring success

Which security overview view tells you coverage is complete and alerts are being resolved
within SLA.
