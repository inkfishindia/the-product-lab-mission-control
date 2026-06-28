<!-- last-updated: 2026-06-11 -->
# Mission Control — Fit Evaluation for The Product Lab

**Evaluator:** Harley (Program Director)
**Date:** 2026-06-11
**Repo:** builderz-labs/mission-control @ v2.0.1 (cloned shallow into `mission-control-eval/`)
**Question Dan asked:** evaluate first — is this the operating layer / dashboard for TPL?
**Status:** Evaluation complete. No install run. Recommendation below.

---

## What it actually is

An open-source **AI agent orchestration dashboard** — not a status board. Next.js 16 /
React 19 / TypeScript 5.7, SQLite (better-sqlite3, WAL), Zustand, Tailwind. 32 panels,
101 REST endpoints (OpenAPI 3.1), 577 tests (282 unit + 295 E2E), MIT licensed.

It does four things that matter to us:
1. **Task orchestration** — Kanban (inbox → assigned → in progress → review → quality review →
   done), priority, assignment, sub-agent spawning, multi-project.
2. **Agent fleet management** — register/heartbeat/report lifecycle, status, model config,
   trust scoring. Discovers local agents from `~/.claude/agents/`, `~/.codex/agents/`, `~/.agents/`.
3. **Governance** — "Aegis" quality gates that **block a task reaching `done` without sign-off**,
   plus security audit, secret detection, MCP-call auditing, RBAC (viewer/operator/admin).
4. **Observability** — token/cost tracking, activity feed, memory knowledge graph, real-time
   SSE/WebSocket updates.

## How it connects to Claude Code (important)

Its *native* runtime is **OpenClaw** (a separate agent gateway by the same author). For us,
the relevant integration surfaces are:
- **Claude Code bridge (read-only):** auto-discovers Claude Code sessions from
  `~/.claude/projects/`, extracts token usage/model/cost; surfaces team tasks from
  `~/.claude/tasks/` and `~/.claude/teams/`. **This works with no gateway.**
- **MCP server:** `scripts/mc-mcp-server.cjs` exposes 35 tools — addable to Claude Code via
  `claude mcp add mission-control`. Lets agents read/write MC tasks, agents, memory, tokens.
- **Generic + Claude SDK adapters:** agents register and report task progress over REST.
- **Gateway-optional mode** (`NEXT_PUBLIC_GATEWAY_OPTIONAL=true`): task board, projects,
  agents, sessions, scheduler, webhooks, alerts, cost tracking all run standalone. Only
  live session streaming + agent messaging need the OpenClaw gateway.

## Provenance & security read (you asked to vet)

- **Source:** Builderz Labs / @nyk_builderz. Real, active project (32+ shipped products cited,
  used by MUTX). Donation links present (BuyMeACoffee, Solana address) — normal for OSS.
- **Maturity:** explicitly **Alpha** — "APIs, DB schemas, config formats may change between
  releases." v2.0.1, 39 DB migrations. Mature *engineering*, immature *stability contract*.
- **install.sh read:** clean. `set -euo pipefail`; clones its own repo, generates `.env` via
  a local script, `pnpm install` + `pnpm build`, starts via nohup/systemd/docker. **No remote
  payload execution, no exfiltration, no credential harvesting.** Auto-detects OpenClaw, cleans
  stale PIDs/old logs. Standard installer behavior.
- **Good security signals:** pnpm `minimumReleaseAge: 10080` (won't pull deps <7 days old — a
  real supply-chain guard); RBAC + scrypt hashing; hardened Docker profile; SECURITY.md present.
- **Attack surface to respect:** ships `node-pty` + xterm (a real terminal that can spawn
  shells), `start` binds `0.0.0.0`. README is explicit: change default creds, never expose to
  public internet without `MC_ALLOWED_HOSTS` + TLS reverse proxy. Fine for localhost-only use.

---

## Fit against TPL's constraints

| Dimension | Verdict | Note |
|-----------|---------|------|
| Conceptual fit (Harley + 25 agents, 9 pods) | ✅✅ Strong | This is literally built for fleet orchestration — our exact shape |
| Quality gates ↔ our phase gates + James's QA veto | ✅✅ Strong | Aegis "can't reach done without sign-off" maps perfectly to our doctrine |
| Cost (self-hosted, SQLite, free) | ✅ Good | Fits ₹5K/mo ceiling — software cost is ₹0 |
| Token/cost observability | ✅ Good | We currently have none; this gives per-model spend tracking |
| Claude Code interop | ⚠️ Partial | Read-only bridge + MCP server work; deep auto-dispatch wants OpenClaw gateway (we don't run one) |
| **D-012 — sole operator, nothing that needs a team to run** | ⚠️ Tension | It's a running Next.js service + DB to maintain, secure, keep alive. Real ops cost on one person |
| Stability | ⚠️ Caution | Alpha; schemas may break between releases |
| Maintenance under bootstrap | ⚠️ Caution | Node 22, native addons (rebuild on Node bumps), 39 migrations — non-trivial to babysit |

**The core tension:** it's an excellent fit for the *idea* of this program and a poor fit for
the *constraint* that one person must run everything with no maintenance burden (D-012, and the
operating charter's "nothing that requires a team to run"). It's a service, not a file.

---

## Recommendation

**Don't adopt it as the program operating layer yet. Do trial it locally, read-only, as an
observability cockpit — and let it earn deeper adoption at a gate.**

Rationale: my static cockpit brief gives a zero-maintenance status board but is "dumb." Mission
Control gives real orchestration + cost tracking + quality gates that map beautifully to our
doctrine — but at the cost of running and securing a live Alpha service, which is exactly what
D-012 warns against. The asymmetry: the *read-only* value (see all Claude Code sessions, token
spend, tasks on one live screen) is high and low-risk; the *orchestration* value (auto-dispatch
via OpenClaw) is high but requires re-platforming the agents off Claude Code — a Day-30+
decision, not a now decision.

### Proposed path (staged, reversible)

1. **Now — read-only trial (localhost only).** `pnpm install && pnpm dev`, bind 127.0.0.1,
   point `MC_CLAUDE_HOME` at `~/.claude`. Get the Claude Code session/token/task bridge live.
   Zero changes to how agents work. Evaluate whether the live cockpit beats the static one.
2. **If it proves its worth — add the MCP server** to Claude Code so Harley can read/write MC
   tasks (the Kanban becomes the shared task board you, Colin, and agents see).
3. **Day 30+ gate decision** — only if TPL has revenue + ops load that justifies it: evaluate
   full orchestration (OpenClaw gateway) vs staying file-based. Log as a D-NNN. Mirror the
   Medusa pattern (D-022): trial now, commit when the data earns it.

### Do NOT
- Expose it to the internet, or run the hardened/Docker network profile, for a localhost cockpit.
- Treat Alpha schemas as a system of record — our source of truth stays the files + decision log.
- Let it replace the file-based paper trail. It augments observability; it doesn't own truth.

---

## Open question for Dan

The static "Mission Control" cockpit brief (`handoffs/2026-06-11-harley-to-tobi-dashboard-build-brief.md`)
and this tool now overlap in name and purpose. **Pick one direction:** trial this real tool
read-only (and shelve the static build), or build the static cockpit and keep this for Day-30
orchestration. My recommendation: **trial this read-only first** — if it clicks, the static
build is unnecessary.
