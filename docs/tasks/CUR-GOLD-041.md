# CUR-GOLD-041 — Tier 2 Engineering Rules opt-in (prep)

**Исполнитель:** Cursor · **Статус:** REVIEW · **APPROVED_FOR_CHANGE:** yes (Git-only rules/docs; owner merge GO separate)  
**Источник:** Gold `v0.4.0` / `69dc3548366a1f3a5575832c9d19bbd9e8d3a06d` · parent TASK in `engineering_playbook_gold`

## Scope
Добавить optional `.cursor/rules/32-engineering-rules.mdc` и dependency closure; pin `docs/playbook-sync.md` на `v0.4.0`; краткая ссылка в `AGENTS.md`. Не менять app runtime/CI/PROD/Owner Access.

## Acceptance
1. Manifest содержит source→target hashes для rule 32 + closure.
2. language-tool-profile — project override, не слепой UNSELECTED overwrite.
3. Локальные security overrides сохранены.
4. PR открыт; merge только владельцем.
