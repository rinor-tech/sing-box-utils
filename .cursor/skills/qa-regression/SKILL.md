---
name: qa-regression
description: "Targeted independent QA by actual risk and affected behavior; no redundant review cycles"
---
# qa-regression — Gold Lite Tier 2
**References:** [review/QA rule](../../rules/40-review-qa-rules.mdc), [verification matrix](../../../docs/testing/verification-matrix.md), [QA template](../../../docs/testing/test-report-template.md).

1. Подтверди TASK/AC, разрешённое окружение, diff и команды проверки. Сессия QA не наследует историю автора; отдельно отметить, если независимость невозможна.
2. **Перед чтением реализации** выпиши ожидаемые результаты из TASK/контракта.
3. Если меняется поведение, выполни реальные проверки на безопасном DEV: основной путь и **минимум один негативный либо граничный кейс** (если неприменим — обоснуй); соседнюю регрессию — по фактическому риску. Для чисто документационной LOW-правки тесты продукта не требуются.
4. Документируй конкретный запуск/вход, ключевой вывод и PASS/FAIL/BLOCKED/NOT TESTED. Не называй чтение diff успешным запуском.
5. Баг-репорт: шаги, ожидаемое, фактическое, доказательство и severity по [risk](../../../docs/governance/proportionate-review-standard.md).
6. После двух неудачных исправлений одной ошибки автором — fresh context по [systematic-debug](../systematic-debug/SKILL.md) в оставшемся лимите трёх циклов (счётчик **не обнуляется**) внутри согласованного пакета. При исчерпании — STOP к владельцу. Не создавай новый GO, TASK или PR ради этого.
7. Для MEDIUM одна независимая сессия review+QA; для HIGH отдельная QA от review. Повторять лишь затронутое. Без обязательных CI, E2E, 100% покрытия или PROD-запуска.
