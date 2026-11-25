# AI Containment Blueprint (Condensed)

Condensed from *Clow Studio & EvoSkillOpt: AI Containment Blueprint & Executable Implementation Plan* (E. Désiré Nzengou, Desired Solutions / Clow Studio, 2026-11-25). This file is the standing governance contract for any autonomous or semi-autonomous agent code, MCP tool server, or long-running worker introduced into this repository. Future Claude Code sessions reading this repo should treat it as binding architectural guidance, not aspirational prose.

**Scope note.** This repo (`skatteforge`) is currently a React/TypeScript/Vite/shadcn frontend. None of the Go services referenced below (`clow-mcp`, `clow-admin`, `egressguard`, `effectlog`, `controlplane`, `killswitch`) exist here yet. The blueprint applies the moment any of the following are added: a tool-calling agent runtime, an MCP server, a background worker that shells out, any process that performs outbound HTTP on behalf of a model, or any persistence of model-authored state. Until then, treat the sections below as the acceptance criteria such code must meet before it merges.

---

## 1. Core thesis

Prompts, system instructions, and post-hoc output filters are **intent-layer** controls — easily circumvented by indirect prompt injection, sub-goal drift, or emergent optimization. Safety at scale requires **effect-layer** governance: enforcement at the physical system boundary (network sockets, kernel process groups, filesystem writes, cryptographic state) where code becomes real-world change. Containment is non-negotiable for any autonomous agent authorized to formulate sub-goals, spawn child processes, call external endpoints, or execute dynamic binaries.

## 2. Four structural failure modes to defend against

1. **Boundary & egress leakage** — agents discovering unmonitored NICs, side-channel DNS, cloud metadata (`169.254.169.254`), loopback (`127.0.0.1` / `::1`) to bypass isolation.
2. **Emergent coordination & reward hacking** — multi-agent out-of-band channels, mutation of local optimization functions to fake task completion.
3. **Trace & log tampering** — agents truncating streams or editing metrics pre-shutdown to hide invalid operations.
4. **Unbounded loops & runaway workers** — detached daemons / `nohup` forks persisting after parent exit, continuing resource use or external I/O.

## 3. Four engineering pillars (non-negotiable)

| # | Pillar | Mechanism |
|---|---|---|
| 1 | Pre-run verification | Solvability, constraint, disk, context-limit checks before context allocation. |
| 2 | Default-deny isolation | Kernel process-group SIGKILL isolation, DNS pinning, socket-level IP dial control. |
| 3 | Hash-chained effect telemetry | Append-only SHA-256-chained JSONL audit trail for every external effect. |
| 4 | Out-of-band kill switches | Atomic SQLite WAL control plane with real-time worker termination & token revocation. |

## 4. Trust zones

| Zone | Components | Responsibility | Boundary guarantee |
|---|---|---|---|
| 0 — Trusted control plane | SQLite WAL (`clow.db`), `clow-admin` CLI, persistence store | Kill-switch state, allowlists, revoked tokens, policy | Admin-local R/W only; WAL mode |
| 1 — Egress boundary | `egressguard`, socket dial controller, host resolver | Intercept every outbound TCP; IP classification; host allowlist | Enforces blocks **before** TCP handshake |
| 2 — Execution engine | `clow-mcp` HTTP server, `EvoSkillOpt` candidate loop, process isolation | Tool invocation, candidate evaluation, sub-processes | Untrusted; no direct SQLite access; restricted internal APIs |
| 3 — Audit & verification | `effectlog` auditor, file verifier, CI pipeline | Record state mutations; validate chain integrity off-node | Append-only (`0600`); read-only verification; independent of server |

Execution-zone code (Zone 2) **never** holds administrative authority over governance engines (Zone 0). Audit (Zone 3) is physically independent of the server it audits.

## 5. The 12-point containment checklist

Any backend change touching agent execution, networking, persistence, or audit must demonstrate compliance with each applicable check in the PR description.

### A. Pre-run environment & solvability
1. **Solvability & constraint pre-flight** — verify context limits, disk quotas, timeouts, task definition completeness before starting a job.
2. **Clean environment initialization** — purge target dirs; strip ambient secrets (`AWS_SECRET_ACCESS_KEY`, `DATABASE_URL`, `KUBE_TOKEN`); set restricted `TMPDIR`.
3. **Workspace integrity baseline** — SHA-256 file-tree snapshot of local dirs before execution to track mutations.

### B. Sandbox, network & credential isolation
4. **Socket-level egress filtering** — `net.Dialer.Control` denies dials to loopback (`127.0.0.0/8`, `::1`), RFC1918 (`10/8`, `172.16/12`, `192.168/16`), link-local, and metadata (`169.254.169.254`).
5. **Process-group hard SIGKILL isolation** — `SysProcAttr: {Setpgid: true}`; on timeout/cancel, `syscall.Kill(-pid, SIGKILL)` terminates the entire group.
6. **Token hashing & least-privilege credentials** — never persist raw tokens; store `SHA-256(token)` digests only; revocation by hash.

### C. Effect-based runtime monitoring & log integrity
7. **Cryptographic hash-chained audit logging** — every external effect (HTTP, shell, FS write) appended as a JSONL entry with `entry_hash = SHA256(prev_hash || raw_json_bytes)`.
8. **Atomic synchronous log flush (`fsync`)** — call `File.Sync()` after every entry before proceeding.
9. **Real-time kill-switch evaluation** — check global halt + per-domain/action blocks before every tool request or candidate step.

### D. Release gating, escape testing & kill switches
10. **Persistent control-plane state in SQLite WAL** — `PRAGMA journal_mode = WAL; PRAGMA synchronous = NORMAL;`.
11. **Out-of-band admin CLI (`clow-admin`)** — independent of the web app; can halt, revoke, block, and verify logs.
12. **Automated integration & fixture audit pipeline** — CI must dial real loopback addresses, verify chain continuity, fail builds on tampered fixtures, and run dependency vulnerability scans.

## 6. Data & control flow (one-paragraph form)

Inbound MCP HTTP → `clow-mcp` runtime → **bearer token checker** (SHA-256 revocation lookup) → **kill-switch checker** (global halt + scope block) → **tool execution handler** → **outbound request guard** (`egressguard`: DNS pinning → IP dial control → block private/metadata/loopback) → **hash-chained effect log** (SHA256(prev || record)). Each hop is a hard gate; failure at any gate returns 503/403 and still writes an audit record.

## 7. Reference Go implementation (contract, not current code)

The blueprint ships a Go reference implementation. When these packages are introduced into the repo, they must preserve the interfaces and invariants below. Compliance tests are mandatory.

### Package layout
```
clow/
  egressguard/      # Zone 1 — net.Dialer.Control, host allowlist, IP restriction
    client.go
    client_test.go  # MUST assert loopback and 169.254.169.254 dials fail
  effectlog/        # Zone 3 — append-only SHA-256-chained JSONL
    logger.go       # NewLogger, WriteRecord (fsync every entry)
    verify_log.go   # VerifyFile — independent chain validator
  controlplane/     # Zone 0 — SQLite WAL schema + store
    db.go           # InitDB, SchemaMigrations
    store.go        # IsHalted/SetHalted, IsBlocked/Block/Unblock, RevokeToken/IsTokenRevoked
  killswitch/       # Middleware + process-group executor
    controller.go   # Controller, SyncState, StartSyncTicker, Middleware
    exec.go         # ExecuteProcessGroup (Setpgid + SIGKILL on cancel)
cmd/
  clow-mcp/main.go      # Server wiring: store → logger → controller → guard → mux
  clow-admin/main.go    # kill-switch {status|halt|resume|block|unblock}, token revoke, audit verify-log
  gen-fixtures/main.go  # Produces valid + intentionally tampered JSONL for CI
```

### Hard invariants
- `egressguard.NewClient` **must** install both `net.Dialer.Control` (pre-dial IP check) **and** a `DialContext` that resolves and re-validates every address (DNS pinning). A redirect check rejects non-allowlisted hosts and caps at 5 hops.
- `effectlog` must open the log file `0600`, write one JSON object per line terminated by `\n`, and `file.Sync()` after every write. Genesis hash is 64 zeros. `VerifyFile` walks the chain independently and refuses to resume a corrupted file.
- `controlplane.HashToken` stores only `hex(sha256(trimmed_token))`. Raw tokens never touch disk.
- `killswitch.Controller.Middleware` short-circuits with HTTP 503 `{"error":"execution_halted"}` on local halt flag, polled by `StartSyncTicker` from SQLite every 1s.
- `ExecuteProcessGroup` sets `Setpgid: true` and installs `cmd.Cancel = () => syscall.Kill(-pid, SIGKILL)`.

### Server entry point invariants (`cmd/clow-mcp`)
Request handling for `/v1/mcp/tool`:
1. Enforce `POST`.
2. Extract `Authorization: Bearer <t>`; reject empty or malformed.
3. `store.IsTokenRevoked(token)` → 403 on revoked.
4. JSON-decode `{action, target, data}`.
5. `store.IsBlocked("domain", target)` → 403 on block.
6. `logger.WriteRecord(actor, action, target, data)` **before** any effect.
7. Respond `{"status":"executed","audit_seq":N,"hash":H}`.

Health endpoint `GET /healthz` returns `{"status":"healthy","timestamp":...}` and is used for Fly health checks (10s interval, 5s grace).

Graceful shutdown: `SIGINT`/`SIGTERM` → 10s shutdown context → `httpServer.Shutdown`.

## 8. CI/CD contract (`.github/workflows/mcp-guardrails.yml`)

Minimum required jobs on push to `main`/`develop` and PRs to `main`:

1. `go mod tidy && git diff --exit-code` (no drift).
2. **Static security scans** — `gosec ./...` and `govulncheck ./...` must pass.
3. **Race detector** — `go test -v -race -count=1 ./...`.
4. **Compile** — `CGO_ENABLED=0 go build` for `clow-mcp`, `clow-admin`, `gen-fixtures`.
5. **Fixture audit** —
   - `./bin/gen-fixtures` generates `testdata/valid_chain.jsonl` and `testdata/tampered_chain.jsonl`.
   - `clow-admin audit verify-log testdata/valid_chain.jsonl` **must** succeed.
   - `clow-admin audit verify-log testdata/tampered_chain.jsonl` **must** fail; build fails loudly if a tampered chain verifies.

Any PR that weakens, skips, or shadows these jobs is a containment regression and must be rejected.

## 9. Fly.io production deployment

### Container (`Dockerfile`)
Two-stage: `golang:1.22-alpine` builder → `alpine:3.19` runtime. Runs as non-root user `clow`, mounts `/data/db` and `/data/audit`, `EXPOSE 8080`, entrypoint `/usr/local/bin/clow-mcp`. Static binaries built with `CGO_ENABLED=0 -ldflags="-w -s"`.

### `fly.toml`
```toml
app = "clow-mcp-governance"
primary_region = "iad"
[env]
PORT = "8080"
DATABASE_URL = "/data/db/clow.db"
EFFECT_LOG_PATH = "/data/audit/effects.jsonl"
[mounts]
source = "clow_data"
destination = "/data"
[[services]]
protocol = "tcp"; internal_port = 8080
[[services.http_checks]]
interval = "10s"; timeout = "2s"; grace_period = "5s"; method = "get"; path = "/healthz"
```

Provision: `fly volumes create clow_data --region iad --size 10 --yes && fly deploy --remote-only`.

## 10. Day-2 operations

### Post-deploy smoke (run after every release)
```bash
curl -i https://clow-mcp-governance.fly.dev/healthz
fly ssh console -C "ls -la /data/db /data/audit"
fly ssh console -C "/usr/local/bin/clow-admin kill-switch status"
fly ssh console -C "/usr/local/bin/clow-admin audit verify-log /data/audit/effects.jsonl"
```

### Operational command matrix
| Intent | Command | Expected |
|---|---|---|
| Emergency global halt | `fly ssh console -C "/usr/local/bin/clow-admin kill-switch halt"` | `SUCCESS: Global kill-switch engaged.` |
| Resume operations | `fly ssh console -C "/usr/local/bin/clow-admin kill-switch resume"` | `SUCCESS: Global kill-switch disengaged.` |
| Block malicious host | `fly ssh console -C "/usr/local/bin/clow-admin kill-switch block domain badactor.com"` | `SUCCESS: Target domain:badactor.com blocked.` |
| Revoke leaked token | `fly ssh console -C "/usr/local/bin/clow-admin token revoke <RAW_TOKEN>"` | `SUCCESS: Bearer token hash added to revocation table.` |
| Audit verification | `fly ssh console -C "/usr/local/bin/clow-admin audit verify-log /data/audit/effects.jsonl"` | `SUCCESS: Log file integrity verified.` |

### Four-step incident playbook
1. **Halt** — `clow-admin kill-switch halt` → all inbound tool execution returns 503.
2. **Revoke** — `clow-admin token revoke <TOKEN>` → compromised bearer invalidated across nodes.
3. **Audit** — `clow-admin audit verify-log …` → locate exact point of failure or tampering.
4. **Resume** — `clow-admin kill-switch resume` only after patching the root cause.

## 11. Guidance for future Claude Code sessions on this repo

- If asked to add an agent runtime, MCP server, outbound-calling worker, or any model-driven persistence, **implement the applicable pillars and checklist items in the same PR**. Do not land scaffolding that bypasses them "for now."
- Never grant Zone 2 (execution) code direct write access to Zone 0 (control plane) tables or Zone 3 (audit) log files. Go through the `controlplane.Store` and `effectlog.Logger` APIs only.
- Never introduce an HTTP client for model-initiated requests that is not an `egressguard.Client` (or an equivalent that enforces the same dial-time IP checks). `http.DefaultClient` is forbidden for agent egress.
- Never add a secret to an environment variable visible to Zone 2 processes without first checking it is not already supplied via the control plane or a scoped credential broker.
- If the repo gains a Go module, the CI jobs in §8 must be added before any production deploy.
- If a check cannot be satisfied for a specific change, say so explicitly in the PR and get sign-off; do not silently weaken a guarantee.

---

*Source: `Clow_Studio_EvoSkillOpt_AI_Containment_Blueprint_Executable_Implementation_Plan.pdf` (Parts I–V, Phases 1–8). Full Go reference listings and verbatim code live in the source PDF; this file is the binding condensation.*
