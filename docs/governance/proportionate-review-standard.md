# Gold Lite — Risk & Process Budget
**Status:** DRAFT 0.3.0-rc.1. This file is part of default minimal.

## Classify by actual exposure
Class = realistic damage, public commitments, permissions, data, environment and **verified** recovery. A claimed rollback is not an automatic downgrade.

| Level | Examples | Gate |
|---|---|---|
| LOW | typo, harmless docs, reversible isolated change | author check; no mandatory independent review |
| MEDIUM | nontrivial code/config/integration with bounded blast radius | one independent review and targeted QA; owner scoped GO for runtime change |
| HIGH | live data/secrets, public DNS/MX/PROD, risky SSH/firewall/boot without recovery, irreversible migration | independent review, adequate QA/backup/rollback, explicit owner GO |

**Severity:** BLOCKER = credible data/secret loss or inability to meet goal; MAJOR = material violation of owner requirement or safety gate; MINOR = formatting, harmless link/wording, nonblocking improvement. A Markdown rule changing permissions can be MAJOR.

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
