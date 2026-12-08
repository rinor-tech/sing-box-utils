# Gold Inheritance / Sync Record — sing-box-utils

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.5.0`  
**Pinned source commit SHA:** `d10f71a51ed19008d2cbd1332fe04387b04ff0c8`  
**Annotated tag object:** `1c1ecd8e52d9c03a2bed4809c6c9800b376be8b5` (`v0.5.0`)  
**Project:** `rinor-tech/sing-box-utils`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-09 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-045 (QA severity + pin sync preparatory PR; **no merge** without separate owner GO)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA. Tier 2 engineering + independent QA — **optional** extensions for source-code projects; do not change Tier 0.

## Manifest (minimal Lite + Tier 2 engineering + QA)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `d43f5ed67451874886498f21e7a0daaf6fa892f7` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `d35d7eb5d1692d127ef52058380c3cb34978ebd0` | no |
| `docs/governance/proportionate-review-standard.md` | `docs/governance/proportionate-review-standard.md` | `b1f5fca876c4017e7e43d4a05163e729adee9ec0` | no |
| `.cursor/rules/32-engineering-rules.mdc` | `.cursor/rules/32-engineering-rules.mdc` | `2f668b39cf95dad4e989e89c89525acdb3e43bd4` | no |
| `docs/governance/readable-code-standard.md` | `docs/governance/readable-code-standard.md` | `bb89d112d763074ff534f345489751c39a81689e` | no |
| `docs/testing/verification-matrix.md` | `docs/testing/verification-matrix.md` | `ca242c5d35dc5a4a3cf6661b2298d1e03869fe1d` | no |
| `docs/architecture/language-tool-profile.md` | `docs/architecture/language-tool-profile.md` | template `20375e46825e3c5afe02f53874edb02a45ad5222` → project blob `92a67304997207a8b680bcd15f9e16adf7c06cd5` | **yes** (project-filled; do not overwrite with UNSELECTED) |
| `.cursor/skills/systematic-debug/SKILL.md` | `.cursor/skills/systematic-debug/SKILL.md` | `07d328748e0da276a9ef1225d9fc11d878f81620` | no |
| `.cursor/rules/40-review-qa-rules.mdc` | `.cursor/rules/40-review-qa-rules.mdc` | `f863d7a3d0dbcfd587fe18d27e8211bdfce97c1b` | no |
| `.cursor/agents/qa-tester.md` | `.cursor/agents/qa-tester.md` | `14513964c08f9bbbcdb777606b63af5f428b8bc7` | no |
| `.cursor/skills/qa-regression/SKILL.md` | `.cursor/skills/qa-regression/SKILL.md` | `caed05df089a8a19da2a9fd89465dbd34cbad30f` | no |
| `docs/testing/test-report-template.md` | `docs/testing/test-report-template.md` | `7ed77e08de9b1b1f3d74210bde749b6f954db700` | no |

## Project overrides / preserved local protections
- Audit: routing utility repo; live routes untouched.
- Minimal Lite pin only.

## Tier 2 activation notes
- Rule `32-engineering-rules.mdc` / `40-review-qa-rules.mdc` have `alwaysApply: false`. Cursor/Codex attachment: **NOT TESTED** in this preparatory PR.
- Defect severity MINOR/MAJOR/CRITICAL/BLOCKER is mapped in proportionate-review-standard and optional QA rule/template; change-risk LOW/MEDIUM/HIGH remains separate.
- Local corporate/PROD/secrets/project-root constraints remain stronger than optional coding/QA guidelines.
- No linter/formatter install, no app runtime/CI changes, no Owner Access work, no PROD.

## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации в этом PR.

## Verification
- Cursor rules / Codex AGENTS offline reopen: **NOT TESTED**
- Rule 32/40 IDE attachment (if present): **NOT TESTED**
- No secrets added. No PROD/DNS/MX/admin grants / live services / Owner Access changed.

