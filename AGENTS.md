
## Engineering policy (Tier 2 opt-in)
Для кодовой работы применяй optional правило [.cursor/rules/32-engineering-rules.mdc](.cursor/rules/32-engineering-rules.mdc) вместе с dependency closure из docs/playbook-sync.md (readable-code, verification-matrix, language-tool-profile, systematic-debug). Не дублировать все пункты здесь. Локальные PROD/secrets/project-root ограничения сильнее coding guidelines. IDE attachment rule 32: NOT TESTED в CUR-GOLD-041.

# AGENTS.md — sing-box-utils

Этот проект использует **Gold Lite** `v0.4.0`. Pin/manifest: [docs/playbook-sync.md](docs/playbook-sync.md). Прочитай `.cursor/rules/00-core-principles.mdc`, локальный `90-local-project-overrides.mdc` и два governance docs из manifest.

TASK с целью/границами может прийти короткой фразой владельца: зарегистрируй её в `docs/tasks/` при начале работы без процессного предупреждения. LOW — self-check; MEDIUM — один независимый review; HIGH — по risk standard. Никаких самоссылочных SHA-коммитов или PR ради отчёта. PROD, DNS/MX, реальные данные, секреты и опасные операции — только с отдельным owner approval. Постоянные файлы — только в утверждённом PROJECT_ROOT.

## Project-specific notes
- Do not modify live sing-box routes/services from this governance PR.
