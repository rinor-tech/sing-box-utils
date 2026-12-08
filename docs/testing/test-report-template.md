# QA Report — <TASK ID>

**Среда:** <DEV/STAGE/другое, без PROD без owner GO>  
**Версия/commit:** <target under test>  
**QA-сессия/роль:** <independent context или author self-check для LOW>  
**TASK/AC:** <ссылка>  
**Оракул:** <TASK или утверждённый контракт; сформирован до чтения реализации>

| Case | AC / expected | Command / action | Actual (key evidence) | Verdict |
|---|---|---|---|---|
| QA-001 | <expected> | <reproducible step> | <observed> | PASS/FAIL/BLOCKED/NOT TESTED |

## Дефекты (если обнаружены)
| ID | Steps | Expected | Actual | Evidence | Severity |
|---|---|---|---|---|---|
| D-001 | <steps> | <expected> | <actual> | <short output/link> | MINOR/MAJOR/CRITICAL/BLOCKER |

## Регрессия, непротестированное и остаточный риск
Кратко указать, какие сценарии изменённого поведения проверены, что невозможно проверить и что требует решения владельца. Отсутствие прогона = NOT TESTED, не PASS. Не добавлять полные приватные логи, секреты и самоссылочный commit SHA.
