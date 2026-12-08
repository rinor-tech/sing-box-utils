# Gold Inheritance / Sync Record — sing-box utils

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.4.0`  
**Pinned source commit SHA:** `69dc3548366a1f3a5575832c9d19bbd9e8d3a06d`  
**Annotated tag object:** `28062439fd1666d6bb99f2b89f0783af50be2596` (`v0.4.0`)  
**Project:** `rinor-tech/sing-box-utils`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-08 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-041 (Tier 2 engineering opt-in preparatory PR; **no merge** without separate owner GO)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA. Tier 2 engineering — **optional** extension for source-code projects; does not change Tier 0.

## Manifest (minimal Lite + Tier 2 engineering)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `d43f5ed67451874886498f21e7a0daaf6fa892f7` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `d20bb1d48fee0f95c740d586623b071758120828` | no |
| `docs/governance/proportionate-review-standard.md` | `docs/governance/proportionate-review-standard.md` | `a4239efbeec7b97d29e08cb1d4b07c26c2965449` | no |
| `.cursor/rules/32-engineering-rules.mdc` | `.cursor/rules/32-engineering-rules.mdc` | `2f668b39cf95dad4e989e89c89525acdb3e43bd4` | no |
| `docs/governance/readable-code-standard.md` | `docs/governance/readable-code-standard.md` | `4092c3fddeaf9ebf48d4205bbe5944efd0b691ca` | no |
| `docs/testing/verification-matrix.md` | `docs/testing/verification-matrix.md` | `ca242c5d35dc5a4a3cf6661b2298d1e03869fe1d` | no |
| `docs/architecture/language-tool-profile.md` | `docs/architecture/language-tool-profile.md` | template `20375e46825e3c5afe02f53874edb02a45ad5222` → project blob `92a67304997207a8b680bcd15f9e16adf7c06cd5` | **yes** (project-filled; do not overwrite with UNSELECTED) |
| `.cursor/skills/systematic-debug/SKILL.md` | `.cursor/skills/systematic-debug/SKILL.md` | `07d328748e0da276a9ef1225d9fc11d878f81620` | no |

## Project overrides / preserved local protections
- Audit: routing utility repo; live routes untouched.
- Minimal Lite pin only.

## Tier 2 activation notes
- Rule `32-engineering-rules.mdc` has `alwaysApply: false`. Cursor attachment via Agent-requested / manual enable / globs: **NOT TESTED** in this preparatory PR (honest; not claimed PASS).
- Local corporate/PROD/secrets/project-root constraints remain stronger than optional coding guidelines.
- No linter/formatter install, no app runtime/CI changes, no Owner Access work.


## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации.

## Verification
- Cursor rules / Codex AGENTS offline reopen: **NOT TESTED**
- Rule 32 IDE attachment: **NOT TESTED**
- No secrets added. No PROD/DNS/MX/admin grants / live services changed.
