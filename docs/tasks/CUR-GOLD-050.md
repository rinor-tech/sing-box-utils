# CUR-GOLD-050 — Gold Lite v0.6.0 pin sync

**Исполнитель:** Cursor · **Статус:** REVIEW · **APPROVED_FOR_CHANGE:** yes — owner package GO includes scoped merge after checks  
**Источник:** Gold `v0.6.0` / `f22fecfcd5a647e07be9a6be2d22b8b48e1cf101` · parent TASK in `engineering_playbook_gold`

## Scope
Обновить pin/manifest на `v0.6.0`; синхронизировать изменённый `00-core-principles.mdc` (baseline-first / context flags). Сохранить 0.5.0 QA/severity и локальные overrides. Tier 2 engineering+QA package retained; language-tool-profile override not overwritten. Не менять app runtime/CI/PROD/Owner Access.

## Acceptance
1. Manifest: tag + peeled SHA + hashes; no floating main.
2. Local security overrides preserved; both alwaysApply core flags present.
3. IDE/rule load: NOT TESTED (honest).
4. PR opened; merge under package GO after checks.