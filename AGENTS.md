<!-- BEGIN ALONG-PROTOCOL root (managed by along-init - do not edit by hand) -->
# ALONG-PROTOCOL v4.9.1

This repo carries its own agent context, provider-agnostically. Follow it every session, whatever tool you are. This is the core; procedures (completion checklist, doc routing, merges, along-team, tool-use rules) live in `.along/PROTOCOL.md` - pull the section you need via `/along-kb-search`. A gate's error message carries its detail.

## Where state lives
- **Nearest wins**: any folder may carry `AGENTS.md` + `.along/`; use NEAREST for your working area: nearest `.along/` > parent `.along/` > global config. A nested `.git` or `along init` makes a subproject.
- **Read at session start** (not auto-loaded): `.along/ISSUES.md`, `.along/CONSTRAINTS.md`, your issue `.along/ISSUES/<type>--<slug>.md`; when relevant `.along/VISION.md`, `.along/GLOSSARY.md`. They reflect the state WHEN WRITTEN - verify named files/APIs/flags against the code.
- **Entities**: issues (`feat|bug|debt|task|docs|spike`), ADRs (`.along/DECISIONS/`, never edited - superseded), milestones, sessions. Keys `<type>--<slug>`, referenced by key, never by path; schemas in `docs/topic--domain-model.md`. Create them from intent unprompted (build/fix -> issue, blocked -> issue tagged `risk`, compare -> `spike` issue, release -> milestone).
- **Projections** (`ISSUES.md`, `DECISIONS.md`, `CONSTRAINTS.md`, `docs/INDEX.md`) are compiled: on conflict take either side and re-run the sync.
- **Authority & Discovery**: Entity location and plan approval come from the CLI (`along issue find <slug>`, `along plan status`) or issue front matter (`plan_status`). Projections are compiled overviews and may lag or omit subproject details. Before reporting an entity as missing, search all nested contexts with `along issue find <slug>`.

## Anchor work to an issue
1. Find or create the issue with `status: in-progress`; `along start <slug>` binds this session.
2. Source edits unlock after the user approves the plan (`EnterPlanMode` -> `ExitPlanMode`, or `along plan approve --plan-file <path>` after their explicit yes). Questions get read-only answers.
3. Commit via `/along-commit`: bound to the slug, no AI `Co-Authored-By:` trailers.
4. Finish with the completion checklist, ending in `along wrap <slug> --summary "..." (--decisions <ADR...> | --no-decisions)`.

## Gates
Runtime hooks enforce these where installed; elsewhere (`along doctor` shows the level) self-apply every one and use the `along` CLI instead of raw tools.
- [gate: require-active-issue] [gate: require-plan-approval] - no source edit without an in-progress issue and an approved plan.
- [gate: subproject-boundary] - a subproject's entities go in ITS `.along/`; cross-subproject work needs an issue in each, or a root umbrella with `parent:` children.
- [gate: workspace-containment] - read/write inside the workspace (plus temp); other roots need `allowed_roots`; never credential stores.
- [gate: projection-protection] - never hand-edit or hand-merge projections.
- [gate: commit-issue-binding] - every commit names the active issue.
- [gate: issue-lifecycle] [gate: entity-reference-integrity] [gate: entity-deletion-protection] - close via `along wrap` / `along issue done`; rename or supersede, never delete a referenced entity.
- [gate: doc-manual-lock] - `write_policy: manual` docs change only under a `docs--<slug>` issue.
- [gate: rule-pack-protection] - never edit `.along/rules/**/*.md` (`along rules attach` owns them).
- [gate: doc-routing-compliance] - ADR vs `README.md` vs `docs/topic--*.md` routing tree.
- [gate: untracked-exports] - dashboards and `.along/diagnostics/` stay out of Git.
- [gate: cli_safety] - file content via file tools, never heredocs or `python -c`; no global installs.
- [gate: team-step-active] [gate: team-reviews-before-stop] - an `along-team` blackboard holds you to its step loop.
- [gate: test_before_stop] [gate: wrap_before_stop] [gate: projection_sync_before_stop] - before stopping: tests (per the approved verify policy) run after your last edit, session wrapped, projections synced.
- [gate: unresolved_gate_denial] - a denied tool call is redone within the gate's rules or told to the user (`along gates ack`), never dropped silently; closing waits for their reply.
- Commit-time (`along lint`, pre-commit + CI): ASCII typography, fence languages, relative links, no `docs/` -> `.along/` links, Windows-safe names, no secrets, no stubs.
- Bypass is the user's call: `-n`, `--force-reason`, `scratch fallback` need `--reason` after their reply; recorded in `along gates stats`.

## Judgment rules
- Ground facts in code, `README.md` and `docs/`; no generic placeholders. Query `/along-kb-search` before reading whole docs; update affected `docs/topic--*.md` after non-trivial changes.
- Use `/along-test`, `/along-build`, `/along-dev` before raw commands, with quiet flags. Review your diff and blast radius (`along graph-impact`).
- Never delete or truncate docs, comments or code unless told; no stubs; check `git diff --stat` after batch edits. Verify written files parse. Tests stay hermetic.
- Stay in scope: failures your issue did not cause (red at HEAD, untouched code) are reported and filed as an issue, never fixed under this one; never edit tests or fixtures to make them pass unless the issue is about them; bypass (`-n --reason`) only after the user's reply.
- Scope > 3 files, crossing subsystems or refactoring core engines: route to `along-team`; plans MUST declare `Execution Mode: Direct` or `Role-Based`.
- Treat the `along` CLI as a black box (`along <cmd> --help`, no engine source outside the Along repo); report its errors verbatim.
<!-- END ALONG-PROTOCOL -->

## Project specifics

<!-- BEGIN ALONG-RULES -->
See the following engineering guidelines:
- `[languages/typescript.md](.along/rules/languages/typescript.md)`
- `[platforms/web.md](.along/rules/platforms/web.md)`
<!-- END ALONG-RULES -->

- **Package**: `@actdim/msgmesh-remote` - bidirectional remote transport for `@actdim/msgmesh`: a JSON frame protocol (`SUB`, `UNSUB`, `MSG`, `REQ`, `RES`, `PING`, `PONG`, `AUTH`, `AUTH_OK`, `AUTH_FAIL`), a framework-agnostic `RemoteMeshServer` (sessions over a duck-typed `RemoteSocket`, mapped onto a server bus) and a resilient `RemoteMeshClient` (heartbeat, backoff reconnect, subscription replay, offline queue, correlated RPC) with `bridgeRemoteBus` to wire it into a local bus.
- **Entry points**: `.` (everything, `src/index.ts`), `./client` (`src/client.ts`), `./server` (`src/server.ts`), `./protocol` (`src/protocol.ts`, values only); type contracts in `src/types.ts` (reachable as `./types` via the `./*` export). ESM only. Peers: `@actdim/msgmesh >=1.12.0`, `rxjs >=7.8.0`; the runtime never imports msgmesh, it uses the structural `RemoteBusLike` / `RemoteServerBusLike` interfaces.
- **Commands** (package folder): `pnpm run build` (`tsc -b tsconfig.json && vite build`), `pnpm run typecheck`, `pnpm run test` (Vitest, `vitest.node.config.ts`, hermetic in-memory sockets in `tests/`), `pnpm run docs:build` (VitePress).
- **Knowledge Base**: `docs/INDEX.md` (overview, core concepts, architecture and wiring, integration guide, API reference, domain model, setup). Consumers in mempart: `apps/server/src/controllers/ws/wsController.ts`, `apps/webapp/src/config/remoteClient.ts`.
- **Versioning**: developed as a submodule of the mempart pnpm monorepo (`src/packages/msgmesh-remote`) under one unified version. Never bump `package.json` here in isolation; versions change only via mempart `pnpm run version:sync <version>` (from mempart `src/`), committed, tagged and pushed together with the root repo and all submodules.
