<!-- last-updated: 2026-06-11 -->
# Mission Control — Local Trial Run Notes

**Status:** LIVE trial (read-only cockpit over Claude Code). Localhost only. Set up by Harley 2026-06-11.
**Decision context:** trial read-only, do NOT adopt as operating layer yet. See `EVALUATION-FOR-TPL.md`.

## Access

- **URL:** http://127.0.0.1:3000  (localhost only — NOT exposed to network)
- **Login:** `admin` / `kpSZRYx9Ac7H3f3MJbQjvAX2`
- **API key:** `445abfa70461fab6e3e9706b91faeccb`  (header: `x-api-key:` or `Authorization: Bearer`)

> ⚠️ These creds live in `.env` (plaintext) inside a Google-Drive-synced folder. Localhost-only,
> low risk for a trial. Rotate (re-run `scripts/generate-env.sh` + update `.env`) if this ever
> goes on a network, and never expose port 3000 to the internet without TLS + `MC_ALLOWED_HOSTS`.

## What it's wired to

- **Read-only Claude Code bridge** → `~/.claude` (sessions, token usage, cost, agent defs).
- **Gateway-optional mode** (`NEXT_PUBLIC_GATEWAY_OPTIONAL=true`) — no OpenClaw gateway needed.
  The "Gateway: unhealthy" status is EXPECTED and fine; we don't run a gateway.
- Discovered 19 TPL agents from `~/.claude/agents/` (shown offline = definitions, not live daemons).

## Start it

```bash
cd "/Users/danish/Library/CloudStorage/GoogleDrive-danish@yourdesignstore.in/My Drive/market/the-product-lab-relaunch/mission-control-eval"
PATH="$HOME/.local/bin:$PATH" pnpm dev
# then open http://127.0.0.1:3000
```

(`~/.local/bin/pnpm` is a shim Harley created that calls `corepack pnpm`, since the global pnpm
shim couldn't be installed to /usr/local/bin. Node 22 required — already present.)

## Stop it

```bash
kill $(lsof -nP -iTCP:3000 -sTCP:LISTEN -t)
```

## Notes / caveats

- Running in **dev mode** (heavy: ~780MB RAM). Fine for a trial. For a persistent cockpit, use
  `pnpm build && pnpm start` or a process manager — decide only if we keep it past the trial.
- `node_modules` / `.next` / `.data` live in this Drive-synced folder and will sync. If Drive
  causes trouble, relocate this folder outside Drive (e.g. `~/mission-control`) and re-run.
- This tool does NOT own truth. Source of truth stays the TPL files + `decisions/decision-log.md`.
  Mission Control is observability only during this trial.

## Trial exit criteria (what we're deciding)

Does the live cockpit beat the zero-maintenance static board (shelved brief:
`handoffs/2026-06-11-harley-to-tobi-dashboard-build-brief.md`) enough to justify running a
service under D-012? Revisit at the Day-30 review; deeper orchestration (OpenClaw) is a separate,
later D-NNN.
