# Claude.md - SAID-ts Development Guide

## Lane
SAID lane definition. Every path below is relative to this lane's root.

- SAID.lane:         said-ts
- SAID.version:      said@0.28.0
- SAID.starter:      said-ts@0.4.0
- SAID.docs-root:    docs/
- SAID.mounts:       [server/]
- SAID.feature-spec: docs/features/<id>.md
- SAID.task-log:     docs/features/<id>.tasks.md
- SAID.working:      docs/working/<id>/
- SAID.id-shape:     <FEAT><NN>-TS-<NN>
- SAID.adr-prefix:   ADR-TS-*
- SAID.surface:      api
- SAID.reviewers:    [api-schema]
- SAID.commands:     cd server && make pre-commit
- SAID.profile:      code

## Project Overview
**Project**: SAID-ts - Structured AI Delivery for TypeScript
**Vision**: Generic boilerplate for AI-native TypeScript development with structured workflows
**Architecture**: Composable layers - Core (Bun + Zod + Biome) + optional: Web, MCP, Storage, External API, Skills

**Composability**: Other layers (e.g., a frontend SPA) may be added as sibling directories with their own `CLAUDE.md`. Each stacked layer is fully self-contained - see that directory's `CLAUDE.md` when working there.

### The dual layer: one service, HTTP and/or MCP

A feature's business logic lives once in `<name>.service.ts` (+ `<name>.schema.ts`). The delivery layers are **optional adapters over that one service**, added per feature:

- **`<name>.module.ts`** — the HTTP layer (Hono routes, mounted under `/api/v1/<feature>`).
- **`<name>.tools.ts`** — the MCP layer (a `create<Feature>Tools(service)` factory whose methods wrap the service result in `ok()` / `err()` from `lib/mcp.ts`).

`features/health/` is the exemplar — it ships **both** adapters over one `health.service.ts`; `features/users/` ships **only** the HTTP module. A feature adds the MCP layer without duplicating the core; a behaviour is defined once and exposed per layer.

### Surface pick at roll time (SAID)

Which surface a deploying project declares is a **deployment-topology** choice, not an architecture one:

- **Hosted server** (an HTTP API, optionally MCP-over-HTTP on the same transport) → the `api` surface, gated by the `api-schema` Checker (`http-call` capture) in `docs/ux/feature-ux-rules.md`.
- **Local tool server** (stdio MCP the client spawns) → the `mcp` surface, gated by the `mcp-schema` Checker (`process-spawn` capture) in the registry's `mcp` section.

**This starter ships the `api` surface** (see the `## Lane` block) — that stays as the default. A project that deploys said-ts as a stdio tool server flips its own lane to `surface: mcp` / `reviewers: [mcp-schema]`; a hosted deployment keeps `api`. Either way the registry ships both rule sets and both Checkers, so the consumer picks without re-authoring the contract.

## Quick Start
Start with **this file only**. Then load deeper context by task - see **Implementation References** (what to read before changing code) and **Context Loading** (what to load, when).

## Implementation References (Check BEFORE changing code)

| Creating/Changing...                        | Read First                                        |
|---------------------------------------------|---------------------------------------------------|
| Project structure                           | `docs/adr/ADR-TS-S01-repository-structure.md`     |
| TS setup / frameworks                       | `docs/adr/ADR-TS-S02-typescript-project-setup.md` |
| New business feature                        | `docs/adr/ADR-TS-S03-feature-structure.md`        |
| External API wrappers                       | `docs/adr/ADR-TS-S06-pure-service-modules.md`     |
| DI: deps, mocks, stubs                      | `docs/adr/ADR-TS-S05-dependency-injection.md`     |
| Coding conventions (how-to, code patterns)  | `docs/conventions.md`                             |
| Architecture overview                       | `docs/vision.md`                                  |

## Context Loading Strategy

**Start light → add as needed → keep the working set lean (< ~50k tokens).**
When this starter is stacked under a root orchestrator, the root owns progressive loading - trim this to a pointer.

**1. Session start (always):** this guide.

**2. Add by task type:**
- Code review / understanding → `docs/conventions.md`
- Architecture → `docs/vision.md` + `docs/idea.md` + `docs/adr/`

**3. Load implementation files (only when editing):**
- Feature work → `server/src/features/xxx/`
- Infrastructure → `server/src/lib/` + `server/src/middleware/`

## File Structure
- `docs/`
  - `idea.md` - business context (why)
  - `vision.md` - technical architecture (what)
  - `conventions.md` - code patterns (how)
  - `process-<id>.md` - the process this repo runs, imported by `CLAUDE.md` § Process
  - `features/` - the process's specs, task logs and templates (§ Process): read `README.md` for structure reference
  - `adr/ADR-TS-XXX-topic.md` - architecture decisions

## Navigation Map

| Type              | Location                         | Load When                             |
|-------------------|----------------------------------|---------------------------------------|
| Feature code      | `server/src/features/<name>/`    | building a feature                  |
| Infrastructure    | `server/src/lib/`                | editing shared libraries              |
| Configuration     | `server/src/config/`             | editing config resolution             |
| Middleware        | `server/src/middleware/`         | web layer: editing middleware         |
| Database schema   | `server/prisma/schema.prisma`    | storage DB layer: changing data model |
| Tests             | Alongside code (`*.test.ts`)     | writing/debugging tests               |
| ADRs              | `docs/adr/ADR-TS-XXX-topic.md`   | an architectural decision             |

## Development Commands

All commands run from `server/` directory:

```bash
cd server && make dev            # Start dev server (Web) or MCP server
cd server && make test           # Run all tests
cd server && make test-one K=<expr>  # Re-run the matching tests (bun test -t); nothing matched fails
cd server && make format         # Format code (Biome)
cd server && make lint           # Lint code (Biome)
cd server && make typecheck      # Type-check (tsc --noEmit, catches deprecations)
cd server && make db-studio      # Storage DB layer: Open Prisma Studio
```

## Significant ADRs (skill-referenced)

This table binds SAID STARTER ADRs shortnames -> this lane's concrete ADR file

| SAID shortname | This project's ADR file | Consumed by |
|---|---|---|
| feature-structure-ADR | `docs/adr/ADR-TS-S03-feature-structure.md` | `/said:impl` |
| service-adapter-ADR | `docs/adr/ADR-TS-S05-dependency-injection.md` | `/said:impl` |
| earn-its-place-ADR | — not yet promoted; the threshold is stated in `docs/adr/README.md` | `/said:review-qa`, `/said:debrief` |

`service-adapter-ADR` companion: `docs/adr/ADR-TS-S06-pure-service-modules.md` defines the external-API wrapper shape; S05 carries the injection/mocking discipline the skills actually cite (mock services are runtime-selected production code — tests wire deps at the composition root, **never** `vi.mock()`).

A task's `Refs:` line may cite either the shortname or the ADR path — `/said:review-qa` matches both against `docs/qa/feature-qa-checklist.md`. That checklist does not exist in this starter, so `Refs:` cites currently surface as WARN (operator-verify) rather than mechanical PASS/FAIL; the mechanical gates come from **Quality Gates** below (`R-GATE-*`).

## Core Principles
- **Context Efficiency** - Load only what you need
- **KISS** - Simple solutions over complex
- **MVP First** - Working version, then improve
- **Test Everything** - Untested code is broken code
- **Type Safety** - Zod schemas for runtime validation, TypeScript for compile-time

## Claude Code Reminders
- **Before each implementation step, re-read `## Earned rules` and name the ids you apply.**
- **Before starting a unit of work (feature, task)**, re-read the process rules (`## Process rules` of the imported process).
- **Context Management**: Start with this guide only, add incrementally
- **File Loading**: Only load files you're actively editing
- **Quality Gates**: Always run `cd server && make pre-commit` before marking complete
- **Read First**: Always read files before editing them
- **Diagrams**: Use Mermaid or nested outlines - NEVER ASCII art/pseudographics
- **Markdown**: one line per paragraph; bullets one line each; no hard-wrap; prefer lists over tables - use tables only when necessary

## Documentation Rules
IMPORTANT: NEVER use ASCII/Unicode box-drawing characters for diagrams.
Use instead:
1. **Mermaid** (preferred for complex flows)
2. **Nested outlines** (simpler alternative)

## Quality Gates
Before marking complete:
- [ ] `make test` pass - R-GATE-TEST
- [ ] `make typecheck` clean - R-GATE-TYPECHECK
- [ ] `make lint` clean - R-GATE-LINT
- [ ] `make format` clean - R-GATE-FORMAT
- [ ] `make build` succeeds - R-GATE-BUILD
- [ ] No merge conflicts

---

**Usage Philosophy**: Start minimal, expand thoughtfully, clean up regularly.

---

## Earned rules
Full context in linked ADR or files:
- **R-TS-01** — Dependency injection: all dependencies flow through the composition root (entry-point file) → docs/adr/ADR-TS-S05-dependency-injection.md
- **R-TS-02** — Services receive dependencies via constructor injection; modules are factory functions → docs/adr/ADR-TS-S05-dependency-injection.md
- **R-TS-03** — Never import singletons directly — always pass through the composition root → docs/adr/ADR-TS-S05-dependency-injection.md
- **R-TS-04** — Web layer: composition root is `app.ts` via `createApp()` → docs/adr/ADR-TS-S05-dependency-injection.md
- **R-TS-05** — MCP layer: composition root is `index.ts`, where services are created and tools registered → docs/adr/ADR-TS-S05-dependency-injection.md
- **R-RELEASE-01** — Releases of this repo follow its release ADR → docs/adr/ADR-TS-S07-release-procedure.md
- **R-COMMIT-01** — Commits follow the process's rule R-PROCESS-COMMIT → CLAUDE.md#process

## Process
The process this repo runs (how work is planned, built, checked and closed) is the file imported below.
<!--To change the process, write `docs/process-<id>.md` and import it instead; to switch the process off, comment out the import (`ADR-TS-S01` § The process is a file the instructions import). -->
<!--TODO: @docs/process-<id>.md-->

<!-- PROJECT-SPECIFIC SECTION - intentionally empty in the said-ts starter.
     A consuming app appends its Route Map / Data model / Key Files here
     (Model A: one file = template + project section). -->

## Hard constraints
<!-- Custom standing directives for this project, one line each (for example "never run a test against the developer's own database"). They bind every session, agent and process; a broken one is a P0 in any review. Empty until the project defines one. -->
