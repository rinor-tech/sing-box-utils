# AGENTS.md — sing-box-utils

Этот проект использует Gold Lite `v0.8.0` (полный source SHA в [docs/playbook-sync.md](docs/playbook-sync.md)). До работы прочитай `.cursor/rules/00-core-principles.mdc`, `.cursor/rules/90-local-project-overrides.mdc`, `docs/governance/project-repository-standard.md`, `docs/governance/proportionate-review-standard.md` и релевантную TASK; остальные зависимости — по manifest и необходимости. Не полагайся на напоминание владельца.

## Engineering policy (Tier 2 opt-in)
Для кодовой работы применяй optional правило [.cursor/rules/32-engineering-rules.mdc](.cursor/rules/32-engineering-rules.mdc) вместе с dependency closure из docs/playbook-sync.md (readable-code, verification-matrix, language-tool-profile, systematic-debug). Не дублировать все пункты здесь. Локальные PROD/secrets/project-root ограничения сильнее coding guidelines. IDE attachment rule 32: NOT TESTED в CUR-GOLD-055.

## Independent QA policy (Tier 2 opt-in)
Для поведенческих изменений применяй optional [.cursor/rules/40-review-qa-rules.mdc](.cursor/rules/40-review-qa-rules.mdc), агент qa-tester, Skill qa-regression и [test-report-template](docs/testing/test-report-template.md). Severity дефектов: MINOR/MAJOR/CRITICAL/BLOCKER по risk standard; отдельно от LOW/MEDIUM/HIGH change-risk. IDE attachment rule 40: NOT TESTED в CUR-GOLD-055. Локальные PROD/secrets/project-root ограничения сильнее.

TASK с целью/границами может прийти как короткая фраза владельца: зарегистрируй её в Git при начале работы без процессного предупреждения. Не выходи за scoped owner GO. LOW — self-check, MEDIUM — один независимый review, HIGH — по risk standard. Никаких самоссылочных SHA-коммитов или отдельных PR ради отчёта. PROD, DNS/MX, реальные данные, секреты и опасные операции требуют отдельного owner approval. Cloud First: работай через Git в облаке по умолчанию; локальный clone только по необходимости, с соблюдением ограничений данных и GO. Создавай проектные файлы внутри PROJECT_ROOT, временные — в gitignored `.tmp/`, управляемые worktree — настраиваемый `WORKTREE_ROOT`; штатный Cursor и автоматические служебные записи инструментов — исключение, не изменения их конфигурации агентом. Перед внешней записью укажи что/куда/зачем, постоянные внешние артефакты и секреты требуют явного GO.

## Project-specific notes
- Do not modify live sing-box routes/services from this governance PR.
