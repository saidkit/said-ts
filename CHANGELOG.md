# Changelog — said-ts

The releases of this TypeScript SAID starter, newest first. A cloned project records which release it is based on in its `## Lane` block (`SAID.starter:`, beside `SAID.version:` for the said plugin); this file says what each release is. Versions follow [semver](https://semver.org/). The repo's tags `v1.1`, `v1.2` and `v1.3` predate the 0.x releases and are not releases of this file; a release is tagged `said-ts-v<semver>` (ADR-TS-S07).

## said-ts@0.4.0 - 2026-12-17

Upgrade an existing lane with `upgrade/said-ts-0.4.0.md` (read-only checks C1-C5, no engine script).

- ADR-TS-S01, a new section "The process is a file the instructions import": the repo's process lives in `docs/process-<id>.md`, imported by the one live line of a `## Process` section after `## Earned rules`; it says what a process file holds and must not hold, and what stays in `CLAUDE.md` whatever the process. The separator in its Related line is a comma.
- `docs/process-said.md` (new) is the process every SAID starter ships, the same file: its own rules in a `## Process rules` section (`R-PROCESS-UNIT`, the unit of work; `R-PROCESS-DONE`, before a task is marked complete its spec and task log are updated, the former gate line "Feature / task log updated"; `R-PROCESS-COMMIT`, the session commits each task to the feature branch when it closes green, the default branch moves only by a release); a per-change loop without the step "Wait - Get approval before coding"; the phases Scope, Act, Inspect, Debrief, `/said:review-ux` at each task's close and the Inspect gates (`/said:review-feature`, `/said:review-qa`, `/said:accept`) once every task is Done; a `## Feature organization` section and the Task Log Rules.
- `CLAUDE.md`: `## Workflow Process`, `## SAID workflow` and `## Task Log Rules` move to `docs/process-said.md` (the Spec TOC line and the Task Log bullets of this starter alone are not carried); the feature rows of Implementation References, Context Loading and the Navigation Map, the task-log line of Quality Gates and the commit-policy reminder are removed, and the process's `## Feature organization` says what the feature rows said. A `## Process` section holds its import, shipped as the TODO comment `<!--TODO: @docs/process-<id>.md-->` for the repo to fill, and a `## Hard constraints` section ends the file. `## Earned rules` names the commit policy in an `R-COMMIT-01` line that points to `R-PROCESS-COMMIT`; a project overrides the policy by rewriting that line. Reminders gain a line that re-reads the process rules before a unit of work, and the Quality Gates reminder names `cd server && make pre-commit`. The `## Lane` prose is one line; `## File Structure` is a nested list in place of the box-drawing tree, with the process file; the Significant ADRs intro and its "SAID shortname" column, and the Earned rules heading, are reworded.
- ADR-TS-S07, the release procedure (new): the tag `said-ts-v<semver>`, the landing branch, who pushes, when a release is done, and the steps; `CLAUDE.md` names it in a new `R-RELEASE-01` line. The ADR index and the README list it.
- README: the `process-<id>.md` line; the ADR list names versions and upgrades and the release procedure.
- `docs/conventions.md`: the line "No commits without explicit user request." is removed; the commit policy is `R-COMMIT-01`.
- `server/Makefile`: `make test-one K=<pattern>` re-runs the tests whose name matches (`bun test -t`); a filter that matches nothing fails.
- `upgrade/import-off-check.sh` (new): checks on a signed-in Claude Code that the live import expands and its off forms (an HTML comment, a code span) do not; it exits non-zero when either fails, the live control included.
- `upgrade/said-ts-0.4.0.md` (new): the playbook for a lane on 0.3.0, checks C1-C5.
- `server/`: the quality gate `make pre-commit` passes again: Biome's import order in 13 files, and the two `delete process.env` lines of `src/config/config.test.ts` become `Reflect.deleteProperty`; no lane action.
- `docs/ux/feature-ux-rules.md`: the applies-to line of the every-feature rule separates its items with commas, as said-py's does; no lane action.

## said-ts@0.3.0 - 2026-11-22

- The `## Lane` block is stamped `said@0.28.0`.
- The SAID phases are named Scope, Act, Inspect, Debrief in the workflow section; the numbered phases are gone.

## said-ts@0.2.0 - 2026-11-04

- The `## Lane` block is stamped `said@0.26.0`: the lane passes the said upgrade checks up to that release.
- The task template carries the operator-question hold: the `**Blocked-on question:**` field and the `## Lifted holds` section, lifted only by a recorded ruling.
- `SAID.code-mount` is now the list key `SAID.mounts: [server/]`.
- Each earned rule ends with one link to its record.
- Prose no longer spells the surface key a second time.

## said-ts@0.1.0 - 2026-09-09

Initial versioned release of the **said-ts** TypeScript-core SAID starter.

- The `ADR-TS-S01..S05` spine (repository structure, TypeScript project setup, feature structure, pure service modules · dependency injection).
- The `server/` core: a Bun + Hono + Zod feature-based backend with an HTTP API layer (`app.ts`) and an MCP layer (`index.ts`), Prisma storage, and per-feature modules under `server/src/features/`.
- The `docs/` context spine (conventions, ADRs · feature specs) and the append-only task-log discipline.
- Full SAID surface-contract shape: 
  - `SAID.key:` lane block with `SAID.surface: api` + `SAID.reviewers: [api-schema]`, 
  - the `docs/ux/feature-ux-rules.md` representation registry, 
  - a per-feature `Surface:` field, 
  - and the `## Earned rules` contract with `SAID.profile: code`.
