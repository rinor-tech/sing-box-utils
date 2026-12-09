# Gold Inheritance / Sync Record — sing-box-utils

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.8.0`  
**Pinned source commit SHA:** `76c10bece567ba14bd6a67c411f88fa47671758f`  
**Annotated tag object:** `93e282c070b76b333de6a9ae6703e25501cd6bb6` (`v0.8.0`)  
**Project:** `rinor-tech/sing-box-utils`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-09 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-055 (v0.8.0 pin sync; owner package GO includes scoped merge after checks)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA. Tier 2 engineering + independent QA — **optional** extensions for source-code projects; do not change Tier 0.

## Manifest (minimal Lite + Tier 2 engineering + QA)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `fe1252d24873083b9c9634b5868e94bd44bd3472` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `e2f9aa7288ee1a28ccbd210c397e139b49acac34` | no |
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

## Entrypoints (auto-read)
| Path | Role | Notes |
|---|---|---|
| `AGENTS.md` | Universal agent entry | Based on Gold template `5cea32ed5af606467be569261bf8265b619b55af`; preserves project-specific / historical sections; pin `v0.8.0` |
| `CLAUDE.md` | Claude Code entry | Exact Gold content `43c994c2d3617f947bcb5adf1933e21dabe46bb5` (`@AGENTS.md`); no Claude-specific extras present before sync |
| `.cursor/rules/00-core-principles.mdc` | Cursor alwaysApply core | `alwaysApply: true`; blob `fe1252d24873083b9c9634b5868e94bd44bd3472` |

## Project overrides / preserved local protections
- Audit: routing utility repo; live routes untouched.
- Minimal Lite pin only.

## Tier 2 activation notes
- Rule `32-engineering-rules.mdc` / `40-review-qa-rules.mdc` have `alwaysApply: false`. Cursor/Codex attachment: **NOT TESTED** in CUR-GOLD-055.
- Core alwaysApply includes Cloud First / project locality from v0.8.0; prior QA/severity retained.
- Local corporate/PROD/secrets/project-root constraints remain stronger than optional coding/QA guidelines.
- No linter/formatter install, no app runtime/CI changes, no Owner Access work, no PROD.

## Sync notes (CUR-GOLD-055)
- Pin updated v0.8.0 / peeled `76c10bece567ba14bd6a67c411f88fa47671758f` (annotated tag object `93e282c070b76b333de6a9ae6703e25501cd6bb6`).
- Changed managed blobs vs v0.6.0: core `fe1252d24873083b9c9634b5868e94bd44bd3472`, contract `e2f9aa7288ee1a28ccbd210c397e139b49acac34`; AGENTS entrypoints + root `CLAUDE.md`.
- Risk / override template / Tier2+QA optional package blobs **unchanged** — preserved as installed.
- Cumulative-release extension / CI: **not newly activated**. KPBS open PR #72 (CUR-GOLD-048) left untouched beyond this main pin.
- Cursor/Codex/Claude IDE attachment & fresh discovery: see Gold report CUR-GOLD-055 (Cloud may be NOT VERIFIED; local NOT TESTED).
- No Owner Access / PROD / live services / product code / secrets changes.

## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации в этом PR.

## Verification
- Cursor / Codex / Claude Cloud discovery: pending CUR-GOLD-055 matrix (may be NOT VERIFIED)
- Local modes: **NOT TESTED**
- Core alwaysApply / Rule 32/40 IDE attachment: **NOT TESTED**
- No secrets added. No PROD/DNS/MX/admin grants / live services / Owner Access changed.
