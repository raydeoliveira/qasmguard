---
name: qasmguard
description: Zero-dependency TypeScript OpenQASM 2.0/3.0 preflight linter, circuit profiler, statevector/stabilizer simulator, Pauli grouper, equivalence verifier, hardware-topology SWAP router, and Willow/Qualtran FTQC estimator exposed via CLI (--json/--describe), HTTP 402 Streamable HTTP MCP, and Apify Actor / Standby MCP.
---

# qasmguard

Zero-dependency TypeScript OpenQASM 2.0/3.0 simulator, SWAP router, and FTQC resource oracle (`node >= 22.18.0`). Version `0.1.0`.

## CLI Discovery & Invocation

- Inspect machine-readable commands, schemas, flags, exit codes, and side-effect classes:
  `node src/adapters/cli.ts --describe --json`
- Always pass `--json` for structured stdout envelope `{ schema_version: 1, ok, tool, data, error }`.
- Validate parameters without network or socket side effects via `--dry-run`.
- Non-interactive execution fails fast with exit `2` when required input is missing, `3` when `--input <file>` or `--qasm-file <file>` is missing/unreadable, and `4` when domain limits are exceeded.
- Unified bitstring and Pauli observable convention: `q0_lsb` (`bitstr[n - 1 - k]` and `obs[n - 1 - k]` act on `q[k]`).

Subcommands (`8`):
- `lint` (`q_lint_qasm`) — Free: OpenQASM 2.0/3.0 lexer, AST parser, and 15 static preflight/endianness checks (`--strict` exits `1` on warnings/errors).
- `profile` (`q_profile_circuit`) — Free: DAG critical-path depth, gate histogram, Clifford+T counts/T-depth, and NISQ survival fidelity for `willow-105`, `sycamore-54`, `ibm-heron-133`, `ionq-forte`.
- `simulate` (`q_simulate`) — Free: Exact complex `Float64Array` dense statevector (`<= 12` qubits) and bit-packed CHP Clifford stabilizer (`<= 256` qubits) simulator with Mulberry32 seeded shots (`<= 100,000`) and Pauli expectation values (`<= 64`).
- `pauli-group` (`q_pauli_group`) — Free: Symplectic Pauli parser (`<= 2,048` terms), QWC & General Commuting graph coloring, and Neyman variance-optimal shot allocation.
- `equiv` (`q_equivalence_check`) — Metered (`$0.005`): Exact unitary (`<= 6`Q) and multi-probe statevector/stabilizer (`<= 12`Q non-Clifford, `<= 256`Q Clifford) equivalence verifier with global-phase and qubit-endianness reversal (`endianness_reversed`) diagnostics (`--strict` exits `1` when inequivalent).
- `route` (`q_transpile_route`) — Metered (`$0.01`): Deterministic SABRE-style bidirectional SWAP router for `willow-105`, `sycamore-54`, `ibm-heron-133`, `ionq-forte`, `line`, `ring`, and `customEdges`.
- `ftqc` (`q_ftqc_estimate`) — Metered (`$0.02`): Willow/Qualtran (`Lambda=2.14`, `1.1 us`), `optimistic-superconducting`, `trapped-ion`, and `neutral-atom` surface-code distance, `15-to-1-distillation` / `cultivation` factory sizing, runtime, and Pareto trade-off sweep.
- `serve-mcp` — Start local Streamable HTTP `402` MCP server (`--host`, `--port 0..65535`) or newline-delimited stdio JSON-RPC 2.0 MCP server (`--stdio`, billing bypassed locally).

Reference fixtures (`fixtures/`, source checkout):
- `fixtures/bell_qasm2.qasm` — 2-qubit OpenQASM 2.0 Bell state (`node src/adapters/cli.ts simulate --qasm-file fixtures/bell_qasm2.qasm --shots 1024 --seed 42 --observables ZZ,XX --json` or `route --qasm-file fixtures/bell_qasm2.qasm --preset willow-105 --json`).
- `fixtures/h2_sto3g_pauli.json` — 5-term H2 STO-3G Pauli Hamiltonian (`node src/adapters/cli.ts pauli-group --input fixtures/h2_sto3g_pauli.json --json` -> `groupCount: 2`, `compressionRatio: 2.5`).
- `fixtures/ftqc_willow_100q.json` — 100-logical-qubit Willow `15-to-1-distillation` FTQC input (`node src/adapters/cli.ts ftqc --input fixtures/ftqc_willow_100q.json --json` -> `codeDistance: 53`, `totalPhysicalQubits: 104466710`, `factoryCount: 595`, `estimatedRuntimeSeconds: 0.58883`).

## Streamable HTTP MCP (`2025-03-26`)

- **Hosted endpoint**: `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp`
- **Live Browser Demo**: `https://www.raymonddeoliveira.com/software#qasmguard-example`
- **Apify Store & Example**: `https://apify.com/raydeoliveira/qasmguard-mcp` · `https://apify.com/raydeoliveira/qasmguard-mcp/examples/bell-circuit-lint`
- **Official MCP Registry**: `https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fqasmguard/versions/latest`
- **Glama Server & Connector**: `https://glama.ai/mcp/servers/raydeoliveira/qasmguard` · `https://glama.ai/mcp/connectors/io.github.raydeoliveira/qasmguard`
- **Polar Pro Checkout (`$29` one-time)**: `https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?utm_source=github&utm_medium=listing&utm_campaign=qasmguard&utm_content=skill&utm_term=en`
- `GET`/`HEAD /health` — Service status, version, protocol version, tool count (`7`).
- `GET`/`HEAD /llms.txt` — Plain-text agent quickstart with free/metered tools, `claude mcp add`, and payment headers.
- `GET`/`HEAD /.well-known/mcp/server-card.json` (and `GET`/`HEAD /`) — Tool catalog, `pricing`, `quickStart`, auth methods, and `polarCheckoutUrl`.
- `POST /mcp` — JSON-RPC 2.0 (`initialize`, `ping`, `tools/list`, `tools/call`; flat Draft-07 tool schemas without `oneOf`/`anyOf`/`allOf` and read-only/idempotent MCP `annotations`; non-POST returns `405` with `Allow: POST, OPTIONS`; CORS exposes `Mcp-Session-Id`; notifications return HTTP `202`; body `> 262,144` bytes returns `413`; invalid JSON returns `400`; JSON-RPC batch of 1 to 64 messages returns an array with one response per request and none for notifications; `[]` or `> 64` returns `-32600`; `id: null` returns `-32600`).

Authentication for metered tools (`q_equivalence_check`, `q_transpile_route`, `q_ftqc_estimate`):
1. `PAYMENT-SIGNATURE` (or `X-PAYMENT` / `Authorization: Payment`) — x402 v2 deferred `/verify` -> tool execution -> `/settle` (`PAYMENT-RESPONSE` header on `200`; validation errors never settle).
2. `X-Polar-License-Key` — Polar.sh `/validate`: HTTP `200`, `status` exactly `granted`, `benefit_id` equal to the server's `POLAR_BENEFIT_ID` (unset: every key gets `402`), no past `expires_at`.
3. `Authorization: Bearer <token>` — Constant-time SHA-256 lookup against `API_KEYS_CSV`; a token that matches no key falls through to the licence and payment checks.

Missing or invalid credentials on metered `tools/call` fail closed with HTTP `402`, `PAYMENT-REQUIRED`, and `WWW-Authenticate`.

## Apify Actor & Standby MCP

- **Actor mode** (`src/adapters/apify_main.ts`): Reads `INPUT` (`{ tool, arguments }` or `{ calls: [{ id?, tool, arguments }] }`), pushes each result to the Dataset before charging its `.actor/pay_per_event.json` event, and writes `OUTPUT` (`succeeded`, `failed`, `skipped`, `chargedEvents`, `stopReason`). Only successful metered calls are charged. On `APIFY_IS_AT_HOME=1`, `chargeEvents: false` is ignored. Stops before a metered call exceeding `ACTOR_MAX_TOTAL_CHARGE_USD`. Exit codes checked in order: `1` storage/charge error, `5` charge rejected, `0` at least one call succeeded, `5` spending limit reached with 0 succeeded, `2` invalid `INPUT` or 0 succeeded.
- **Standby mode** (`APIFY_META_ORIGIN=STANDBY` or `QASMGUARD_APIFY_MODE=standby`): Binds `ACTOR_WEB_SERVER_PORT` / `PORT` (`4321` default, `"0"` supported), answers `GET /` with `x-apify-container-server-readiness-probe` with HTTP `200`, ignores internal `apify_api_*` / runtime tokens during unauthenticated Standby PPE fallback (`STW-011`), and charges PPE per successful metered call.

## Exit Codes

`0` success | `1` runtime or `--strict` failure | `2` usage or validation error | `3` I/O or missing `--input` file | `4` domain limit exceeded | `5` internal error | `130` `SIGINT`
