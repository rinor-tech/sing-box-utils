# Language / tool profile — sing-box-utils

**Статус:** OPTIONAL / Gold Lite Tier 2. Один профиль на проект. Gold ничего не устанавливает.
**Engineering rule:** [32-engineering-rules](../../.cursor/rules/32-engineering-rules.mdc).
**Source template blob (Gold v0.4.0):** `20375e46825e3c5afe02f53874edb02a45ad5222` — project-filled override.

| Поле | Выбор проекта |
|---|---|
| Язык и версии runtime | POSIX shell; JSON config |
| Naming / project style | Доменные имена утилит маршрутизации |
| Formatter (и команда) | Существующий стиль; Gold не устанавливает |
| Linter (и команда) | shellcheck при наличии — NOT TESTED здесь |
| Type checker (если применим) | N/A |
| Targeted test command | scripts smoke / healthcheck.sh по TASK |
| Integration / E2E test commands (если нужны) | Live network только с GO |
| Lockfile / dependency pin policy | Фиксировать версии новых зависимостей |
| Безопасность проверок (нет PROD/secrets) | Секреты/ключи не в Git; локальные ограничения сильнее coding rules |

Существующие настройки проекта имеют приоритет.
