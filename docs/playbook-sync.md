# Gold Inheritance / Sync Record — sing-box-utils

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.3.0`  
**Pinned source commit SHA:** `273d80fddc7e242fb5b2603c29ac26d0986771b9`  
**Annotated tag object:** `ad14380a0e8b6a2478f741836004163f47f20017` (`v0.3.0`)  
**Project:** SBU / `rinor-tech/sing-box-utils`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-08 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-037 (preparatory PR; **no merge** without separate owner GO)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA.

## Manifest (minimal Lite)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `d43f5ed67451874886498f21e7a0daaf6fa892f7` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `4ac517e352db67286fca4e6d6ddd02cd65c1f3db` | no |
| `docs/governance/proportionate-review-standard.md` | `docs/governance/proportionate-review-standard.md` | `a4239efbeec7b97d29e08cb1d4b07c26c2965449` | no |

## Project overrides / preserved local protections
- Audit: routing utility repo; live routes untouched.
- Minimal Lite pin only.

## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации.

## Verification
- Cursor rules / Codex AGENTS offline reopen: **NOT TESTED** in this preparatory PR (honest; not claimed PASS).
- No secrets added. No PROD/DNS/MX/admin grants changed.
