# Gold Lite — Canonical Repository Contract
**Status:** Gold Lite 0.5.0 QA extension owner-approved for integration; stable tag/release to verify. Tier 0 default remains Gold Lite 4-file minimal. One contract for all stacks.
**Default process profile:** GOLD Lite for all active projects; GOLD Enterprise = PAUSE. Corporate security / PROD policies remain mandatory; do not grant new agent privileges by adopting Lite.

## Tier 0 (every project)
- `README.md`, `AGENTS.md`, `.gitignore` — project/agent entry.
- `.cursor/rules/` — pinned managed-copy subset with project override.
- `docs/playbook-sync.md` — source URL, stable tag, peeled commit SHA, file-hash manifest, overrides.
- `docs/tasks/<ID>.md` and `current-task.md` — only when assigned; task = goal, scope, acceptance, approval, STOP.
- `docs/agent-reports/<ID>/result.md` — final significant-task evidence; no separate PR for each report.
- `docs/decisions/decision-log.md` — decisions when needed.
Old `00_README.md` is optional. Do not generate empty trees.

### Default managed-copy subset (profile `minimal`)
**Exactly 4 files**, pinned to the same Gold SHA:
1. `.cursor/rules/00-core-principles.mdc`
2. `.cursor/rules/90-local-project-overrides.mdc` (project-modified override)
3. `docs/governance/project-repository-standard.md` (this file)
4. `docs/governance/proportionate-review-standard.md`

The core + this contract already define TASK, Git evidence, scoped GO, risk and PR gates. Other governance detail documents (`task-dispatch-standard.md`, `agent-result-publication-standard.md`), rules, roles and skills are **optional extensions**: copy them only when actually required, together with their dependency closure. Manifest must contain hashes of copied files and approved Gold source tag/SHA. If a link in installed rules points to an absent local file, add the dependency or fail closed; never claim an offline PASS for broken references. No floating `main`.

## Tier 1 (when product work exists)
`docs/plan/master-plan.md` for roadmap; `docs/product/milestones.md` for product milestones; `docs/requirements/business/` and `system/` when BR/SR exists. Do not duplicate milestones or require BR/SR for infrastructure scripts.

## Tier 2 (when code/release exists)
`docs/architecture/`, `docs/adr/`, `docs/testing/`, `docs/releases/`, `CHANGELOG.md` when needed. Executable tests use the stack's conventions. Python: optional `src/` and `tests/`; Go: `go.mod`, optional `cmd/`/`internal/`, `*_test.go`; Bitrix/React/C use their native structures. Do not force a universal `src/`.

### Tier 2 engineering extension — only when code exists
For source-code projects, optionally add `.cursor/rules/32-engineering-rules.mdc` (`alwaysApply: false`) and its dependency closure: `docs/governance/readable-code-standard.md`, `docs/testing/verification-matrix.md`, `docs/architecture/language-tool-profile.md`, and `.cursor/skills/systematic-debug/SKILL.md` **required in the dependency closure when rule 32 is enabled**, because rule 32 links to that Skill. Optional activation of the Skill is separate from required file availability. Record exact source→target hashes in project manifest, confirm Cursor actually applies the rule (by scope/globs or explicit project enablement). This **does not change** the Tier 0 default minimal set of four files and does not impose a new stack, CI, 100% coverage or TDD.

### Tier 2 independent QA extension — when code behavior needs testing
Optional QA package: `.cursor/rules/40-review-qa-rules.mdc` (`alwaysApply: false`), `.cursor/agents/qa-tester.md`, `.cursor/skills/qa-regression/SKILL.md`, `docs/testing/test-report-template.md`. When the QA rule/Skill is copied, also include its **actual relative-link dependency closure**, including `docs/testing/verification-matrix.md`, `.cursor/rules/32-engineering-rules.mdc` and `.cursor/skills/systematic-debug/SKILL.md` where linked (or replace links explicitly and retest). QA requires the **complete Tier 2 Engineering dependency package at the same pinned source SHA**, including `docs/governance/readable-code-standard.md` and `docs/architecture/language-tool-profile.md`. Follow transitive Markdown links from copied files (including source-only TASK links), include the referenced file or explicitly remove/replace that link and recheck. A project already using Tier 2 Engineering may reuse its pinned files; never mix unrelated source SHAs.

QA by risk: LOW author self-check; MEDIUM one fresh independent context for review + targeted QA; HIGH independent QA separate from reviewer. Behavioral QA requires actual runnable evidence; documentation-only changes do not need product tests. None of this expands Tier 0 default minimal, adds separate review PRs, changes PROD privileges or enables Enterprise tooling.

## ID / task / approval
All agents (GPT/CUR/CLA/other registered executors) share **one project task registry** `docs/tasks/`, not separate folders per agent. ID: `<EXECUTOR>-<PROJECT>-<NNN>`, with **one project-wide counter** regardless of executor; no reuse of legacy IDs. Handoff: `<ID> — <short explanation>`, full TASK stored once in Git. DEC-`XXXX`, ADR-`XXXX`. Status (all agents): **BACKLOG → IN PROGRESS → REVIEW → TESTING → DONE**, plus **BLOCKED / PAUSE / REJECTED**. LOW may skip REVIEW/TESTING without extra PR. Permissions are a separate **APPROVED_FOR_CHANGE** field (owner/scope/STOP), never implied by status. Legacy states remain readable; no history rewrite.

A clear owner message is valid TASK input. Agent records/updates TASK without warning about skipped paperwork. **TASK ≠ PROD approval**. No second GO for diagnosis inside approved reversible package; new access/data/public impact needs GO. Chronology belongs in result, not task.

## Critical patches and releases
Critical security/data-loss/runtime patches are implemented in a dedicated `hotfix/<ID>-slug` branch, with targeted tests, owner-approved integration and verified rollback where relevant. After a critical patch is accepted, **prepare its release in a separate `release/<version>` branch** from the approved integrated base; update version/CHANGELOG/release notes and verify target artifact, then owner GO for tag/release/deploy. A hotfix branch is not itself a release branch; do not make a release branch for trivial fixes without an actual release. PROD remains separately gated.

## Git workflow and evidence
Branch usually `feature|fix|docs|spike|experiment/<ID>-slug`; Cursor cloud `cursor/<ID>-slug-<suffix>` is acceptable. **One workstream branch/PR per stage**, not per review/QA; independent findings may be recorded within that PR after primary review. Next stage starts from integrated base, not an unmerged PR stack (exceptions documented). Unneeded review PRs close after evidence is integrated. Don't push product/high-risk changes directly to `main` or force-push. Owner approves material merges. Branch protection must be verified, not assumed.

Evidence = action/check + key result + verdict; don't add commits to include own commit SHA inside result. Commit/PR URL can be shared *after* publication in PR description or chat. LOW self-check, MEDIUM one independent reviewer, HIGH independent review/QA and owner GO; double blind only if owner requests. NOT TESTED ≠ PASS.

## Workspace and upgrades
`PROJECT_ROOT` machine-local; current personal Windows convention: `D:\OneDrive\projects\Rinor\{ascii_slug}` (configurable). Persistent project writes (tasks, reports, source, generated artifacts, release files) only within PROJECT_ROOT; approved external durable output is an explicit exception; never silently fall back to C:. Reading permitted SDK/system paths is not prohibited. Separate per-device Git clones through remote; avoid concurrent syncing of active `.git` through OneDrive. Git stores source/docs/tasks/compact reports/release metadata, not huge archives or secrets. Corporate data follows corporate storage rules.

Bootstrap modes `minimal/product/service/adopt-existing`: inventory → read-only dry-run/diff → scoped GO → pinned copy/manifest → agent discovery and links verification → PR/rollback. Existing v0.2 projects are **not auto-migrated**. Detailed history is preserved in the Gold source at `docs/history/project-repository-standard-v0.2.md` (not required in minimal projects).
