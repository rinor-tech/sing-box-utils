# CUR-GOLD-055 — Gold Lite v0.8.0 pin sync (project copy)

**Executor:** Cursor · **Status:** IN PROGRESS · **APPROVED_FOR_CHANGE:** yes (owner package GO 2026-12-09; Git-only)

## Goal
Update this project's managed Gold Lite pin from `v0.6.0` to exact `v0.8.0` / peeled SHA `76c10bece567ba14bd6a67c411f88fa47671758f` and install automatic entrypoints (`AGENTS.md`, `CLAUDE.md`, Cursor core `alwaysApply: true`).

## In scope
- Four-file managed subset + already-adopted optional rule/skill/dependency closure at pin SHA
- Preserve local overrides, project policies, Tier2+QA where present
- Manifest exact file hashes; ignore `.tmp/`
- No product code; no new CI; no Tier2 on Tier0; no KPBS CUR-GOLD-048 / PR #72 content changes beyond pin files on this branch

## Out of scope / STOP
PROD, servers, secrets, local migration, mass local transfer, permission expansion, force-push, overwrite concurrent Codex work, Owner Access.

## Acceptance
1. `docs/playbook-sync.md` pin = `v0.8.0` / `76c10be…`
2. Core blob `fe1252d…`, contract `e2f9aa7…`, risk unchanged `b1f5fca…`
3. Root `CLAUDE.md` is `@AGENTS.md`; AGENTS lists mandatory auto-read entrypoints
4. Relative links resolve; no unrelated diffs
