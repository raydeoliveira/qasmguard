# Changelog

## 0.1.0
- Implemented zero-dependency Node `>= 22.18.0` TypeScript OpenQASM 2.0/3.0 math & simulation core (`qasm_lexer.ts`, `qasm_expr.ts`, `qasm_gates_math.ts`, `qasm_parser.ts`, `qasm_linter.ts`, `circuit_profiler.ts`, `statevector_sim.ts`, `stabilizer_sim.ts`, `q_simulate.ts`, `pauli_grouper.ts`, `equivalence_checker.ts`, `topology_router.ts`, `ftqc_estimator.ts`) enforcing unified `q0_lsb` ordering and fail-closed `QasmValidationError` bounds.
- Added Dual Human + AI-Agent CLI (`lint`, `profile`, `simulate`, `pauli-group`, `equiv`, `route`, `ftqc`, `serve-mcp`) with `--json`, `--describe`, `--dry-run`, `--strict`, and exit codes `0, 1, 2, 3, 4, 5, 130`.
- Added Streamable HTTP MCP (`2025-03-26`) Cloudflare Worker & local Node server (`src/index.ts`, `http_server.ts`, `stdio_mcp.ts`) with 4 free tools, 3 metered tools (`$0.005`, `$0.010`, `$0.020`), flat Draft-07 schemas, MCP `annotations`, 1..64 JSON-RPC batches, SHA-256 Bearer fall-through, Polar `/validate` bound to `POLAR_BENEFIT_ID`, deferred x402 v2 `/verify` -> `/settle`, and bounded `METER_KV` telemetry.
- Added Apify Actor & Standby MCP (`apify_main.ts`, `apify_adapter.ts`, `.actor/*`, `Dockerfile`) with `STW-018` schema validation, push-before-charge PPE, `ACTOR_MAX_TOTAL_CHARGE_USD` guard, and `STW-011` Standby token hygiene.
- Added discovery and bundle assets (`wrangler.jsonc`, `server.json`, `glama.json`, `SKILL.md`, `README.md`, `scripts/bundle_worker.mjs`).
- Migrated live Cloudflare Worker metered credentials (`API_KEYS_CSV`, `X402_PAY_TO_ADDRESS`, `X402_FACILITATOR_URL`) to account-level Cloudflare Secrets Store bindings with fail-closed `resolveWorkerEnv()` resolution (`tests/secrets_store_bindings.test.ts`), alongside live `POLAR_BENEFIT_ID` and Polar checkout wiring.
