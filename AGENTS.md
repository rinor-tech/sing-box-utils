# AGENTS.md — sing-box-utils

Этот проект использует **Gold Lite** `v0.3.0`. Pin/manifest: [docs/playbook-sync.md](docs/playbook-sync.md). Прочитай `.cursor/rules/00-core-principles.mdc`, локальный `90-local-project-overrides.mdc` и два governance docs из manifest.

TASK с целью/границами может прийти короткой фразой владельца: зарегистрируй её в `docs/tasks/` при начале работы без процессного предупреждения. LOW — self-check; MEDIUM — один независимый review; HIGH — по risk standard. Никаких самоссылочных SHA-коммитов или PR ради отчёта. PROD, DNS/MX, реальные данные, секреты и опасные операции — только с отдельным owner approval. Постоянные файлы — только в утверждённом PROJECT_ROOT.

## Project-specific notes
- Do not modify live sing-box routes/services from this governance PR.
