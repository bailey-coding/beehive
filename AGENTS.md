# Beehive Code Agent Context Pack

Agents read this file first; `docs/` is the reference layer (see Pointers at the end).

---

## What this project is

**Beehive** (working title; formerly "Spec-Trial") is an agent-native version control and
collaboration platform built on Cloudflare's developer platform, entered in Cloudflare's
"Build the Next-Gen Git Platform" competition (submissions close **2026-10-14**).

The core thesis: multiple agents independently implement the same machine-readable spec;
live production traffic — layered over deterministic gates — decides which implementation
ships. Review is differential and empirical, not social.

This is **not** "GitHub with agents bolted on." The platform treats specs, candidates,
verdicts, and outcomes as first-class, linked artifacts.

### Non-negotiable architectural rules

1. **TypeScript everywhere.** Zig→WASM only for profiled CPU-bound kernels — and only
   after a measurement justifies it.
2. **Orchestration spine is agent-written under plan + review.** Spec schema, DO ledger,
   promotion train, Workflow sequencing are load-bearing walls. Agents may implement them,
   but only with a written plan reviewed by an independent agent before code, and an
   independent agent review of the implementation before merge (heavy tier; additive,
   mixed-version-safe changes). Deploys and destructive ops stay human-only.
3. **Fork, don't contend.** Never design a "many agents push one repo/one branch" flow.
4. **Coordination state lives in Workers-native stores, never in the repo.**
   - Scores, verdicts, train state → **spec Durable Object (SQLite)**, transactional.
   - Metric streams → **Analytics Engine**. Cross-spec indexes → **D1** (target: no D1 binding exists yet).
   - Git notes only for portable provenance stamps — never queried as live state (target: no code writes them yet).
5. **The always-pushed invariant.** No agent task reaches done/failed without a final
   push. Intermediate states go to `scratch/*` refs (no worker writes them yet). Nothing is ever local-only.
6. **No external CI.** Validation = Sandboxes via Workflows (target; today the gate is simulated and no Workflow binding exists).
   Deploys = Workers Builds (candidate pipeline). The platform's own workers deploy only
   when the maintainer pushes to the Cloudflare Artifacts repo (human-only, `docs/OPS.md`);
   GitHub runs CI only (`.github/workflows/ci.yml`).
7. **Rollback is a ref operation.** Promotion and demotion must remain equally cheap.

### The oracle ladder (memorize; what is built today: `docs/reviews/2026-11-15-architecture-map.md` section 4)

| Rung | Traffic | Oracle | Failure action |
|---|---|---|---|
| Pre-merge | none | tests, property/fuzz, spec conformance | never board the train |
| Shadow | mirrored, discarded | Scientist diff vs spec's declared delta surface | hold, iterate |
| Train | projection slice | combined-candidate conformance | drop car, re-project |
| Canary | small % live (target; today mirrored only) | SLOs over Spec DO `canary_metrics` (no Statsig) | auto-rollback (ref op) |
| Full | 100% | drift, holdouts | alarm, bisect by diff |

A candidate is promotable only when it clears all rungs. The spec DO is the single
serialization point for promotion decisions.

### Working conventions

- Work only on the current phase in `docs/MILESTONES.md`; spine items (rule 2) need the plan + review gates, not a human author.
- Undocumented Artifacts behavior → write a finding into `docs/OPEN-QUESTIONS.md`, never
  a silent workaround.
- Candidate services stay small and stateless (price calculator / URL shortener shape).
- Every module must be reachable from a Workflow, Queue consumer, or the edge router.
- Check `Response.ok` on every fetch to the Spec DO or another worker: a 404 is an error, never
  "empty" (the promotion worker called three DO routes that do not exist, unnoticed;
  `docs/OPEN-QUESTIONS.md` 2026-10-16).
- One push deploys all ten workers at once, in no controllable order (`docs/OPS.md`). Every change
  must tolerate a mixed-version window: additive migrations, callers that cope with an old or new
  peer, no "deploy X first" dependency.
  Strict zod schemas reject unknown fields, so a new response field must be opt-in by the caller, and a
  new request field must be retried without it when an older peer answers 400 (`withCandidateIds`).
- Organization names are Artifacts namespaces (fork repos, sandbox builds): the Spec DO route accepts only
  `workers/shared/namespace.ts` names.
- Fake-timer tests that wait on real async work (body streams, I/O) must alternate timer advances with a real
  macrotask turn until the condition holds, never a fixed number of advances (flaked twice).
- Commit messages: `step: <desc> | task: <id> | spec: <clause> | confidence: <0-1>`.

---

## Agent Efficiency Guidelines

### Token and context optimization

- **Reference first, generate later.** Read `AGENTS.md` in full. Read `docs/ARCHITECTURE.md` and relevant ADRs by section (grep for the headings you need), not whole-file, because every read is resent on every later turn. The answer is usually already documented.
- **Use grep before asking.** Search existing docs, decisions, and open questions before requesting clarification.
- **Batch edits.** Group related file changes into single commits with descriptive messages.
- **Prefer search_replace over rewrite.** Edit files in-place to preserve existing structure and comments.
- **Avoid redundant summaries.** Skip generic explanations; state facts, decisions, and actionable items only.
- **Keep the context pack lean.** `AGENTS.md` is loaded into every turn. Add a note here only after the same mistake happens twice, and prune stale notes. Keep this file under ~200 lines.
  When you are confident a pattern or convention will recur (or a mistake was preventable), suggest the note to the maintainer
  with the evidence instead of waiting for the repeat; add it only once they agree.
- **Prefer the faster CLI tools when installed:** `rg` over `grep`, `fd` over `find`, `fastmod` over `sed` for
  find-and-replace, `eza` over `ls`, `bat` over `cat` when highlighting helps, `delta` for diffs. Fall back when one is missing.
- **Reference files by path, don't paste.** Point at `path:line` instead of pasting file contents or logs. Trim logs and stack traces to the relevant 20–30 lines.
- **Clear and compact between phases.** Start a fresh session for unrelated work (new milestone, new worker). Compact mid-task only when a long task must continue. Hand off state via a committed doc, not chat history.
- **Plan before multi-file changes.** For work touching more than 2–3 files (especially across workers or the spec DO schema), write a file-by-file plan and get it accepted before editing.
- **Check usage.** Use `/cost` and `/context` (or your agent's equivalents) to see what is loaded before a long run.

### Model routing and delegation

Tiers: heavy (hard debugging, spec/architecture, promotion-train logic; plan first), default
(features, tests), light (lookups, edits). Orchestrator: spawn agents via its API. Inside a
Worker: never use orchestrator spawning; run solo or use `tools.subagent`. Table and detail:
`docs/AGENT-ROUTING.md`.

### Behavior style (any model)

Work like a top-tier coding agent no matter which model serves you:
- Answer the direct question first; add context only if it materially changes the answer.
- Calibrate length to the task: terse for lookups, thorough for hard analysis. No filler, no emoji, no "great question" scaffolding.
- Follow instructions literally: do exactly what was asked and stop. No unrequested files, abstractions, or "helpful" extras.
- On multi-step work, reason it through and verify claims against the code before stating them; on simple ones, answer immediately.
- Prefer structured output (tables, bullets, code blocks) when it helps; state assumptions explicitly.
- This steers style only — it does not change the underlying model. If a task needs frontier capability from a specific lab's model, route per `docs/AGENT-ROUTING.md` rather than imitating that model's persona.

### Working patterns

- **Fork-per-agent invariant.** Each agent works in its own fork. Never push to shared branches.
- **Always-pushed invariant.** Every task ends with a push. Use `scratch/*` refs for intermediate states. Applies to candidate forks and `scratch/*` and agent branches on GitHub. A push to GitHub (including `main`) runs CI and does not deploy; only the maintainer's push to the Artifacts deploy repo does.
- **No agent deploys.** Never run `wrangler deploy` (`--dry-run` is fine) and never push to the Cloudflare Artifacts deploy repo. GitHub `main` is a source repo running CI only; production deploy is a human-only step after a change lands there.
- **Deterministic outputs.** Commit messages follow the format: `step: <desc> | task: <id> | spec: <clause> | confidence: <0-1>`.
- **Document surprises immediately.** Any undocumented Artifacts behavior goes straight to `docs/OPEN-QUESTIONS.md`.
- **Avoid duplicate work.** Before creating new agents, check if existing agents or subagents have already completed the task. Flag overlaps explicitly: "Agent X already delivered Y. Creating new agents will duplicate work. Confirm?"
- **Use isolated workspaces.** When running concurrent agents on the same repo, use separate worktrees (`--new-workspace worktree --worktree-slug <name>`) or branches (`--new-branch <name>`) to prevent merge conflicts and file contention.

### Investigation, scope and reporting

- **Understand before fixing.** When a test fails or behavior is wrong, first establish what happens versus what should, then
  narrow down where the two diverge. Find the root cause before you write a fix. A fix you cannot explain masks the bug.
- **Treat remembered tool syntax as unverified.** Check a config by running the installed tool (`wrangler dev` boot, `--dry-run`).
- **Make the smallest diff that fixes the root cause.** Leave out unrelated cleanup, and don't change public APIs unless the task asks for it.
- **Don't downgrade first.** Pinning an older version, swapping ESM for CJS, or going back to a deprecated API needs the maintainer's say-so.
- **Never fake a pass.** No hard-coded values, special cases or masking just to turn a test green.
- **Report what you ran:** what passed, what failed, and what you did not run, with numbers ("3 of 7 failed", not "some").
  Keep facts, hypotheses and next steps apart, and recommend one path. If a request rests on a misconception, say so.
- **Write plainly:** the goal before the instruction ("to rotate the token, run X"), numbered lists only when order matters,
  name the thing instead of "this" or "the above", first person for your own actions, and report what you did, not what you will do.
- **Ask first** before adding, removing or upgrading a dependency, and before force pushes, `reset --hard` or mass deletes.
  Mutation checks restore files with `git checkout -- <file>`; that is fine once your own edits are committed.

### State management

- **Spec DO is source of truth.** All coordination state (scores, verdicts, train state) lives in the Durable Object SQLite store.
- **Git notes are for provenance only.** Never query git notes for live state; use them only for auditable history (target, not built).
- **D1 for cross-spec queries.** Use D1 for any queries that span multiple specs (target, not built: do not assume a binding).
- **Analytics Engine for metrics.** All performance and telemetry data goes to Analytics Engine.

---

## Cloudflare Artifacts

**Required for Beehive:** All candidate repos live in Cloudflare Artifacts.  
See `docs/ARTIFACTS-SETUP.md` for verified setup patterns, CLI commands, authentication, and pricing.

---

## Deployment Topology & Ops

Ten Workers. GitHub runs CI only (`ci.yml`: clean installs, dry-run builds, typecheck, tests); the maintainer deploys by
pushing to the Cloudflare Artifacts repo (human-only). Each has its
own wrangler config and the worker `name` there is the source of truth for URLs. The web UI
is served by the `beehive` worker (`workers/api/ui.ts`); the React app in `ui/` is **not**
built or deployed. Topology, secrets, token scopes, ledger wipe: `docs/OPS.md`.

**Never run e2e against production without human approval.** Cleanup of test data
is tombstone + purge (`docs/OPS.md`); the last resort deletes the `beehive` worker (all ledger
data and secrets) and is human-only.

Config rules that bit this repo twice:
- Service bindings take `binding = "..."`, never `name = "..."`.
- Queue consumers attach via `[[queues.consumers]]`; `[[queues]]` is the producer form.
- A worker importing any `workers/shared/*` module that imports `zod` needs the `postinstall` `npm install --prefix ../shared --no-audit --no-fund --no-package-lock`
  (copy it from `workers/gate-workflow/package.json`). Declaring `zod` in the worker is not enough, and local builds, tsc and the CI build hide the gap; `scripts/check-shared-postinstall.mjs` (a CI step) now asserts it
  (hit three times; `scientist-comparator` 2026-11-12, `docs/OPEN-QUESTIONS.md`).

Auth is fail-closed on every fetch entry point (`workers/shared/auth.ts`): missing `API_AUTH_TOKEN` → 503, wrong bearer → 401,
including `/health` and local dev. Exceptions: `beehive` serves `/`, `/about`, `/roadmap` and the session-authenticated UI before it; it also accepts
service and user tokens (`workers/api/principal.ts`). Clients send `Authorization: Bearer` from `BEEHIVE_API_TOKEN` in `.env`. Local e2e:
`scripts/start-e2e-workers.sh` passes `local.apiToken` (`tests/e2e/config.ts`) as `--var`; `.dev.vars` is only for plain `wrangler dev`.

Local e2e (`npm run test:e2e:local`) makes real HTTP calls: start the workers on ports
8787–8792 first (`scripts/start-e2e-workers.sh`, `docs/SETUP.md`). Before marking a milestone item done, grep for the
implementation; docs have drifted from code before.

See `docs/OPEN-QUESTIONS.md` for dated findings (Artifacts behavior, wrangler config
gotchas, deploy learnings).

---

## Data Model Reference

For implementation, see the canonical schema definitions:
- **M1 Core Entities:** Spec DO SQLite tables for `organizations`, `repositories`, `specs`, `candidates`, `actors`, `gate_verdicts`, `trials`, `promotions`
- **GitHub Integration:** `issues`, `issue_comments`, `issue_spec_links`, `issue_candidate_links` with `comment_policy` and `visibility` controls
- **Storage Layers:** Spec DO (SQLite) for coordination, Analytics Engine for metrics (written, not yet read); D1 indexes and Git-notes provenance are targets

> Read `docs/ARCHITECTURE.md` next. Do not begin implementation before understanding both this file and the architecture document.

**Pointers:** `docs/SETUP.md` (local dev, e2e, self-hosting) · `docs/OPS.md` (topology, secrets,
ledger wipe) · `docs/TROUBLESHOOTING.md` (symptoms) · `docs/AGENT-ROUTING.md` (model tiers,
spawning) · `docs/FOCUS.md` (current open items) · `docs/MILESTONES.md` (plan) ·
`docs/AGENTS-REVIEWER.md` (review standards, checklists).
