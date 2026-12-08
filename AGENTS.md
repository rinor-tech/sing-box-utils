# AGENTS.md вЂ” sing-box-utils

Р­С‚РѕС‚ РїСЂРѕРµРєС‚ РёСЃРїРѕР»СЊР·СѓРµС‚ **Gold Lite** `v0.5.0`. Pin/manifest: [docs/playbook-sync.md](docs/playbook-sync.md). РџСЂРѕС‡РёС‚Р°Р№ `.cursor/rules/00-core-principles.mdc`, Р»РѕРєР°Р»СЊРЅС‹Р№ `90-local-project-overrides.mdc` Рё РґРІР° governance docs РёР· manifest.

## Engineering policy (Tier 2 opt-in)
Р”Р»СЏ РєРѕРґРѕРІРѕР№ СЂР°Р±РѕС‚С‹ РїСЂРёРјРµРЅСЏР№ optional РїСЂР°РІРёР»Рѕ [.cursor/rules/32-engineering-rules.mdc](.cursor/rules/32-engineering-rules.mdc) РІРјРµСЃС‚Рµ СЃ dependency closure РёР· docs/playbook-sync.md (readable-code, verification-matrix, language-tool-profile, systematic-debug). РќРµ РґСѓР±Р»РёСЂРѕРІР°С‚СЊ РІСЃРµ РїСѓРЅРєС‚С‹ Р·РґРµСЃСЊ. Р›РѕРєР°Р»СЊРЅС‹Рµ PROD/secrets/project-root РѕРіСЂР°РЅРёС‡РµРЅРёСЏ СЃРёР»СЊРЅРµРµ coding guidelines. IDE attachment rule 32: NOT TESTED РІ CUR-GOLD-041.


## Independent QA policy (Tier 2 opt-in)
Для поведенческих изменений применяй optional [.cursor/rules/40-review-qa-rules.mdc](.cursor/rules/40-review-qa-rules.mdc), агент qa-tester, Skill qa-regression и [test-report-template](docs/testing/test-report-template.md). Severity дефектов: MINOR/MAJOR/CRITICAL/BLOCKER по risk standard; отдельно от LOW/MEDIUM/HIGH change-risk. IDE attachment rule 40: NOT TESTED в CUR-GOLD-045. Локальные PROD/secrets/project-root ограничения сильнее.
TASK СЃ С†РµР»СЊСЋ/РіСЂР°РЅРёС†Р°РјРё РјРѕР¶РµС‚ РїСЂРёР№С‚Рё РєРѕСЂРѕС‚РєРѕР№ С„СЂР°Р·РѕР№ РІР»Р°РґРµР»СЊС†Р°: Р·Р°СЂРµРіРёСЃС‚СЂРёСЂСѓР№ РµС‘ РІ `docs/tasks/` РїСЂРё РЅР°С‡Р°Р»Рµ СЂР°Р±РѕС‚С‹ Р±РµР· РїСЂРѕС†РµСЃСЃРЅРѕРіРѕ РїСЂРµРґСѓРїСЂРµР¶РґРµРЅРёСЏ. LOW вЂ” self-check; MEDIUM вЂ” РѕРґРёРЅ РЅРµР·Р°РІРёСЃРёРјС‹Р№ review; HIGH вЂ” РїРѕ risk standard. РќРёРєР°РєРёС… СЃР°РјРѕСЃСЃС‹Р»РѕС‡РЅС‹С… SHA-РєРѕРјРјРёС‚РѕРІ РёР»Рё PR СЂР°РґРё РѕС‚С‡С‘С‚Р°. PROD, DNS/MX, СЂРµР°Р»СЊРЅС‹Рµ РґР°РЅРЅС‹Рµ, СЃРµРєСЂРµС‚С‹ Рё РѕРїР°СЃРЅС‹Рµ РѕРїРµСЂР°С†РёРё вЂ” С‚РѕР»СЊРєРѕ СЃ РѕС‚РґРµР»СЊРЅС‹Рј owner approval. РџРѕСЃС‚РѕСЏРЅРЅС‹Рµ С„Р°Р№Р»С‹ вЂ” С‚РѕР»СЊРєРѕ РІ СѓС‚РІРµСЂР¶РґС‘РЅРЅРѕРј PROJECT_ROOT.

## Project-specific notes
- Do not modify live sing-box routes/services from this governance PR.
