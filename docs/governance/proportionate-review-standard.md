# Gold Lite — Risk & Process Budget
**Status:** Gold Lite 0.5.0 owner-approved for release; part of default minimal. Tier 0 membership unchanged.

## Classify by actual exposure
Class = realistic damage, public commitments, permissions, data, environment and **verified** recovery. A claimed rollback is not an automatic downgrade.

| Level | Examples | Gate |
|---|---|---|
| LOW | typo, harmless docs, reversible isolated change | author check; no mandatory independent review |
| MEDIUM | nontrivial code/config/integration with bounded blast radius | one independent review and targeted QA; owner scoped GO for runtime change |
| HIGH | live data/secrets, public DNS/MX/PROD, risky SSH/firewall/boot without recovery, irreversible migration | independent review, adequate QA/backup/rollback, explicit owner GO |

## Defect severity and routing (not change risk)
Severity of a **defect**, not the LOW/MEDIUM/HIGH class of the **change** or TASK status:

| Severity | Meaning | Route |
|---|---|---|
| **MINOR** | Cosmetic / harmless content; no behavior or safety impact | Agent fixes within approved scope, self-check; taste alone never blocks merge |
| **MAJOR** | Reproducible localized functional/requirement defect without money, rights, data, safety or material availability impact | Agent fixes within approved scope with targeted test; after two failed fixes hand off to fresh context within remaining 3-cycle budget |
| **CRITICAL** | Money, rights, data, security, material availability/regression or safety-gate impact where controlled work **can** continue safely | Agent may prepare DEV/scope fix; **independent QA must accept it before integration**; no implicit PROD authorization |
| **BLOCKER** | Continuing work is unsafe: exposed secrets, active data loss or destructive change without verified recovery | **STOP**, notify owner, no resumption until authorized safe plan; afterward apply CRITICAL verification |

**Missing approval, access or testable acceptance criteria** are TASK/QA status `BLOCKED`, not a product defect called BLOCKER. A lower-severity bug in a HIGH-risk environment still follows the HIGH gate: **route = stricter of defect severity and change risk**. Author must not self-downgrade severity; independent reviewer/QA or owner can reclassify with evidence. Uncertain classification uses the higher plausible severity pending review. `MINOR`/`MAJOR` never authorize scope expansion, privileges, secrets, PROD or changes to test expectations. Historical `MAJOR` findings involving safety/money/data are treated as `CRITICAL` on new review; historical records are not mass rewritten.

## Environments
- DEV: isolated, recoverable, no real users/live data/public commitment. One GO covers reversible package.
- STAGE: production-like data or external visibility; review package based on real risk.
- PROD: real users/data or public obligations (MX/DNS, operational email/site); owner GO, QA and rollback required.
Missing recovery console increases network/boot risk **even on DEV**, not ordinary package-install risk. Credentials, exposure, SSH/firewall/kernel/reboot require specific scope and stop rules.

## Fast scoped privilege grants
If the approved action needs elevation, owner can grant the **least necessary privileges quickly**, for a named task, account and time window, with audit, expiration/revocation. Existing project credential and corporate policies prevail. A GO is not a sudo token or authorization for the agent to self-elevate; access changes and PROD still require explicit approval.

## Scoped package GO
GO states purpose, allowed action class, exclusions, duration/session and STOP. Diagnosis/reversible fixes within scope need no new GO. Expanding data, access, network or public blast radius requires new owner approval. Do not ask for each command.

## Process ceiling / no-loop
After **3** prepare/check/fix loops or **3** owner GO requests, or when process documentation exceeds actual useful output, stop the procedural loop and propose bundled approval, recorded residual risk or simpler design. Do not abandon emergency rollback because of counters. Only rerun failed/changed checks; no reviewer-of-review or new PR for report links.

LOW author-check; MEDIUM one independent reviewer; HIGH adequate independence and QA. Two blind assessments only by express owner request; don't pretend Git branches are private to authorized repo users. Owners retain final PROD decisions.
