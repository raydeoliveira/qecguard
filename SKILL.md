---
name: qecguard
description: Zero-dependency TypeScript Stim .dem v1.15 linter, graph/hypergraph inspector, surface/repetition DEM synthesizer, syndrome sampler, Union-Find/MWPM-approx decoder benchmark, Lambda/threshold sweep, and QPU calibration drift shield exposed via CLI (--json/--describe), HTTP 402 Streamable HTTP MCP, and Apify Actor / Standby MCP.
---

# qecguard

Zero-dependency TypeScript Stim `.dem` v1.15 linter, decoder benchmark, threshold sweep, and calibration drift shield (`node >= 22.18.0`). Version `0.1.0`.

## CLI Discovery & Invocation

- Inspect machine-readable commands, schemas, flags, exit codes, and side-effect classes:
  `node src/adapters/cli.ts --describe --json`
- Always pass `--json` for structured stdout envelope `{ schema_version: 1, ok, tool, data, error }`.
- Validate parameters without network or socket side effects via `--dry-run`.
- Non-interactive execution fails fast with exit `2` when required input is missing, `3` when `--input <file>` or `--dem-file <file>` is missing/unreadable, and `4` when R7 amplification, shot, or work-unit limits are exceeded.

Subcommands (`8`):
- `lint-dem` (`qec_lint_dem`) — Free: Stim `.dem` v1.15 lexer, parser, and static preflight validator (`--strict` exits `1` on warnings/errors).
- `inspect-dem` (`qec_inspect_dem`) — Free: Detector/observable/edge counts, hyperedges, max degree, connected components, coordinate bounds, graphlike fraction, and exact graphlike `dEffLowerBound`.
- `synth-dem` (`qec_synth_dem`) — Free: Deterministic rotated-surface (`2d^2-1` physical qubits) and repetition (`2d-1`) `.dem` v1.15 generator calibrated to `willow-105`, `sycamore-54`, or `ibm-heron-133`.
- `sample` (`qec_sample_syndromes`) — Free: Seeded Mulberry32 deterministic syndrome & observable-flip sampler (`<= 100,000` shots, optional raw samples `<= 4,096` shots / `524,288` bits).
- `decode` (`qec_decode_benchmark`) — Metered (`$0.005`): Deterministic Union-Find (`uf`) and lightweight MWPM-approx (`mwpm-approx` or `both`) decoder benchmark reporting `logicalErrorRate`, `perRoundError`, `avgDecodeUs`, and comparison metrics.
- `threshold` (`qec_threshold_sweep`) — Metered (`$0.015`): Multi-distance and multi-noise-scale sweep fitting `lambdaSuppression`, `thresholdEstimate`, `breakEvenMargin`, and Willow baseline comparison.
- `shield` (`qec_drift_shield`) — Metered (`$0.010`): Baseline vs current QPU calibration snapshot drift audit (`PASS | DEGRADED | ABORT_BELOW_THRESHOLD`), supporting both `cycleTimeUs` and `cycleUs`, per-coupler hotspots, and patch relocation guidance.
- `serve-mcp` — Start local Streamable HTTP `402` MCP server (`--host`, `--port 0..65535`) or newline-delimited stdio JSON-RPC 2.0 MCP server (`--stdio`, billing bypassed locally).

## Streamable HTTP MCP (`2025-03-26`)

- **Hosted endpoint**: `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp`
- **Live Browser Demo**: `https://www.raymonddeoliveira.com/software#qecguard-example`
- **GitHub Repository & Skill**: `https://github.com/raydeoliveira/qecguard` (`npx skills add raydeoliveira/qecguard`)
- **Apify Store & Example**: `https://apify.com/raydeoliveira/qecguard-mcp` · `https://apify.com/raydeoliveira/qecguard-mcp/examples/surface-code-dem-lint`
- **Official MCP Registry**: `https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fqecguard/versions/latest` (`io.github.raydeoliveira/qecguard`)
- **Glama Server & Connector**: `https://glama.ai/mcp/servers/raydeoliveira/qecguard` · `https://glama.ai/mcp/connectors/io.github.raydeoliveira/qecguard`
- **Polar Pro Checkout (`$29` one-time, 3 activations)**: `https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?utm_source=github&utm_medium=listing&utm_campaign=qecguard&utm_content=skill&utm_term=en`
- `GET`/`HEAD /health` — Service status, version, protocol version, tool count (`7`).
- `GET`/`HEAD /llms.txt` — Plain-text agent quickstart with free/metered tools, `claude mcp add`, and payment headers.
- `GET`/`HEAD /.well-known/mcp/server-card.json` (and `GET`/`HEAD /`) — Tool catalog, `pricing`, `quickStart`, auth methods, and `polarCheckoutUrl`.
- `POST /mcp` — JSON-RPC 2.0 (`initialize`, `ping`, `tools/list`, `tools/call`; flat Draft-07 tool schemas without `oneOf`/`anyOf`/`allOf` and read-only/idempotent MCP `annotations`; non-POST returns `405` with `Allow: POST, OPTIONS`; CORS exposes `Mcp-Session-Id`; notifications return HTTP `202`; body `> 262,144` bytes returns `413`; invalid JSON returns `400`; JSON-RPC batch of 1 to 64 messages returns an array with one response per request and none for notifications; `[]` or `> 64` returns `-32600`; `id: null` returns `-32600`).

Authentication for metered tools (`qec_decode_benchmark`, `qec_threshold_sweep`, `qec_drift_shield`):
1. `PAYMENT-SIGNATURE` (or `X-PAYMENT` / `Authorization: Payment`) — x402 v2 deferred `/verify` -> tool execution -> `/settle` (`PAYMENT-RESPONSE` header on `200`; validation errors never settle).
2. `X-Polar-License-Key` — Polar.sh `/validate`: HTTP `200`, `status` exactly `granted`, `benefit_id` equal to the server's `POLAR_BENEFIT_ID` (unset: every key gets `402`), no past `expires_at`.
3. `Authorization: Bearer <token>` — Constant-time SHA-256 lookup against `API_KEYS_CSV`; a token that matches no key falls through to the licence and payment checks.

Missing or invalid credentials on metered `tools/call` fail closed with HTTP `402`, `PAYMENT-REQUIRED`, and `WWW-Authenticate`.

## Apify Actor & Standby MCP

- **Actor mode** (`src/adapters/apify_main.ts`): Reads `INPUT` (`{ tool, arguments }` or `{ calls: [{ id?, tool, arguments }] }`), pushes each result to the Dataset before charging its `.actor/pay_per_event.json` event, and writes `OUTPUT` (`succeeded`, `failed`, `skipped`, `chargedEvents`, `stopReason`). Only successful metered calls are charged. On `APIFY_IS_AT_HOME=1`, `chargeEvents: false` is ignored. Stops before a metered call exceeding `ACTOR_MAX_TOTAL_CHARGE_USD`. Exit codes checked in order: `1` storage/charge error, `5` charge rejected, `0` at least one call succeeded, `5` spending limit reached with 0 succeeded, `2` invalid `INPUT` or 0 succeeded.
- **Standby mode** (`APIFY_META_ORIGIN=STANDBY` or `QECGUARD_APIFY_MODE=standby`): Binds `ACTOR_WEB_SERVER_PORT` / `PORT` (`4321` default, `"0"` supported), answers `GET /` with `x-apify-container-server-readiness-probe` with HTTP `200`, ignores internal `apify_api_*` / runtime tokens during unauthenticated Standby PPE fallback (`STW-011`), and charges PPE per successful metered call.

## Exit Codes

`0` success | `1` runtime or `--strict` failure | `2` usage or validation error | `3` I/O or missing `--input` file | `4` domain limit exceeded | `5` internal error | `130` `SIGINT`
