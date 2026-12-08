# CUR-GOLD-045 — Gold Lite v0.5.0 QA severity pin sync (prep)

**Исполнитель:** Cursor · **Статус:** REVIEW · **APPROVED_FOR_CHANGE:** yes (Git-only rules/docs; owner merge GO separate)  
**Источник:** Gold `v0.5.0` / `d10f71a51ed19008d2cbd1332fe04387b04ff0c8` · parent TASK in `engineering_playbook_gold`

## Scope
Обновить pin/manifest на `v0.5.0`; синхронизировать `proportionate-review-standard` и `project-repository-standard`. Добавить optional QA package (rule 40, qa-tester, qa-regression, test-report-template) и обновить readable-code; сохранить language-tool-profile override. Не менять app runtime/CI/PROD/Owner Access.

## Acceptance
1. Manifest содержит source tag, peeled SHA и file hashes; без floating main.
2. Локальные security overrides сохранены.
3. IDE/rule load: NOT TESTED (honest).
4. PR открыт; merge только владельцем.