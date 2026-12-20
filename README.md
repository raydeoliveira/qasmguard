# Qasmguard

Qasmguard checks OpenQASM 2.0 and 3.0 circuits, simulates up to 12 qubits with a statevector or 256 with Clifford gates, and reports measurement counts and Pauli expectations.

[![raydeoliveira/qasmguard MCP server](https://glama.ai/mcp/servers/raydeoliveira/qasmguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/qasmguard)

## Quick Start

Open the [Bell circuit example](https://www.raymonddeoliveira.com/software#qasmguard-example), expand **Connect MCP, run sample, or view specs**, then select **Run circuit**. With seed `42`, the 1,024 shots split between `11` (530) and `00` (494).

To run the same circuit with curl, send this free request. It also asks for the `ZZ` and `XX` Pauli expectations.

```bash
curl -q -fsS --max-time 15 https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"q_simulate","arguments":{"qasm":"OPENQASM 2.0;\ninclude \"qelib1.inc\";\nqreg q[2];\ncreg c[2];\nh q[0];\ncx q[0],q[1];\nmeasure q -> c;\n","shots":1024,"seed":42,"observables":["ZZ","XX"]}}}'
```

In `result.structuredContent`, look for `counts: {"11":530,"00":494}` and `measurementOrder: "q0_lsb"`. The `ZZ` and `XX` expectations both round to `1`.

Simulating the Bell circuit is free. To compare two circuits up to a global phase, [open the equivalence check](https://www.raymonddeoliveira.com/software#example=q_equivalence_check). Each hosted check costs $0.005 via x402 or accepts a [$29 Qasmguard Pro key](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?utm_source=github&utm_medium=listing&utm_campaign=qasmguard&utm_content=readme&utm_term=en).

[Try Qasmguard on Apify](https://apify.com/raydeoliveira/qasmguard-mcp). Run the prefilled 2-qubit OpenQASM 2.0 Bell circuit lint sample, then open the default dataset. The single row reports `data.valid` as **`true`**, `data.qubits` as **`2`**, `data.gateCount` as **`2`**, and `data.summary.errors` as **`0`**. This example uses zero paid Actor events.

### Group an H2 STO-3G Hamiltonian with Pauli coloring

Send the 5-term 2-qubit H2 STO-3G Hamiltonian (`IZ`, `ZI`, `ZZ`, `XX`, `YY`) to `q_pauli_group` with General Commuting (`gc`) grouping:

```bash
curl -fsS --max-time 15 https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"q_pauli_group","arguments":{"terms":[{"pauli":"IZ","coeff":0.39793742484318045},{"pauli":"ZI","coeff":-0.39793742484318045},{"pauli":"ZZ","coeff":-0.01128010425623538},{"pauli":"XX","coeff":0.09046559989211578},{"pauli":"YY","coeff":0.09046559989211578}],"strategy":"gc","totalShots":1000}}}'
```

`IZ`, `ZI`, `ZZ` commute qubitwise and `XX`, `YY` commute together, reducing 5 separate measurement circuits to 2 commuting groups with Neyman variance-optimal shot allocation.

### What a two-cent FTQC estimate returns

For a `100`-logical-qubit circuit with `1,000,000` T-gates (`tDepth: 10000`, `measurementCount: 100`) targeting `1%` total algorithm failure (`targetTotalError: 0.01`) on `willow-superconducting` (`Lambda = 2.14`, `p = 0.0014`, `15-to-1-distillation`), `q_ftqc_estimate` (`fixtures/ftqc_willow_100q.json`) computes:

| Calculated result | Value |
|---|---:|
| Surface-code distance (`codeDistance`) | `53` |
| Total physical qubits (`totalPhysicalQubits`) | `104,466,710` |
| Magic-state factories (`factoryCount`) | `595` |
| Estimated runtime (`estimatedRuntimeSeconds`) | `~0.59 s` |
| Achieved total error (`achievedTotalError`) | `~0.0029` |

To reproduce the calculation locally via CLI (`qasmguard ftqc --input fixtures/ftqc_willow_100q.json --json`) or via metered MCP `q_ftqc_estimate` (`$0.02`/call via x402 v2 or a `$29` perpetual [Polar Pro key](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?utm_source=github&utm_medium=listing&utm_campaign=qasmguard&utm_content=readme&utm_term=en)), pass these exact JSON arguments:

```json
{"logicalQubits":100,"tCount":1000000,"tDepth":10000,"measurementCount":100,"hardwareProfile":"willow-superconducting","factoryType":"15-to-1-distillation"}
```

## What It Does / What It Does Not Do

| Surface / Tool | Tier / Price | What It Does |
|---|---|---|
| `q_lint_qasm` / `qasmguard lint` | Free (`$0`) | OpenQASM 2.0/3.0 lexer, AST parser, and 15 static preflight checks (register bounds, duplicate qubits, gate arity, expression div-by-zero, recursive gates, `q0_lsb` endianness hint) |
| `q_profile_circuit` / `qasmguard profile` | Free (`$0`) | DAG critical-path depth, gate histogram, Clifford+T counts and T-depth, and NISQ survival fidelity for `willow-105`, `sycamore-54`, `ibm-heron-133`, `ionq-forte` |
| `q_simulate` / `qasmguard simulate` | Free (`$0`) | Exact `Float64Array` dense statevector (`<= 12` qubits) and bit-packed CHP Clifford stabilizer (`<= 256` qubits) simulation, Mulberry32 seeded shots (`<= 100,000`), and Pauli expectation values (`<= 64`) |
| `q_pauli_group` / `qasmguard pauli-group` | Free (`$0`) | Symplectic Pauli parser (`<= 2,048` terms), QWC and General Commuting graph coloring, and Neyman variance-optimal shot allocation |
| `q_equivalence_check` / `qasmguard equiv` | Metered (`$0.005`) | Exact unitary (`<= 6`Q) and multi-probe statevector/stabilizer (`<= 12`Q non-Clifford, `<= 256`Q Clifford) equivalence check with global-phase and `endianness_reversed` diagnostics |
| `q_transpile_route` / `qasmguard route` | Metered (`$0.01`) | Deterministic bidirectional heuristic SWAP router for `willow-105`, `sycamore-54`, `ibm-heron-133`, `ionq-forte`, `line`, `ring`, and `customEdges` |
| `q_ftqc_estimate` / `qasmguard ftqc` | Metered (`$0.02`) | Willow/Qualtran (`Lambda=2.14`, `1.1 us`), `optimistic-superconducting`, `trapped-ion`, and `neutral-atom` surface-code distance, `15-to-1-distillation` / `cultivation` factory sizing, runtime, and Pareto trade-off sweep |
| HTTP `402` MCP & stdio MCP | MCP `2025-03-26` | Cloudflare Worker at `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` (`GET`/`HEAD /health`, `/llms.txt`, `/.well-known/mcp/server-card.json`, `POST /mcp` with 1..64 JSON-RPC batches, Free, Bearer, Polar `/validate`, deferred x402 v2 `/verify`+`/settle`) plus `serve-mcp --stdio` |
| Apify Actor & Standby MCP | PPE / Standby | Single (`{ tool, arguments }`) and batch (`{ calls }`) Dataset/`OUTPUT` runs plus Standby HTTP `/mcp` with readiness probe and Pay-Per-Event charging |

**What It Does Not Do**:
- No physical QPU hardware drivers, pulse-level scheduling, or paid IBM/Braket/Google cloud quantum credentials (`$0` Day 1 stateless compute only).
- No remote QASM URL fetching (inline bounded payloads only; `<= 262,144` bytes per payload).
- Statevector simulation is strictly bounded to `<= 12` qubits (`4,096` amplitudes); Clifford stabilizer simulation is bounded to `<= 256` qubits.

## Install & Uninstall

Version `0.1.0` · [Release notes](https://github.com/raydeoliveira/qasmguard/releases/tag/v0.1.0)

Use the hosted endpoint with `curl` or any MCP client. The public GitHub repository contains documentation, skill metadata, and packaging manifests. The local CLI and tests require a source checkout.

Use Node.js `>= 22.18.0` to run the TypeScript source directly. There are no npm dependencies. The 44 TypeScript files in `src/` total 392,321 bytes. Run the tests from the source directory.

```bash
node --test tests/*.test.ts
node --test e2e/*.test.ts
```

An earlier macOS benchmark on Node.js `v25.9.0` measured the median of five runs after one warm-up. The Bell simulation took 166.3 ms (156.6–168.0 ms) and the Willow FTQC estimate took 162.9 ms (153.7–164.3 ms).

Install the agent skill reference from GitHub:

```bash
npx skills add raydeoliveira/qasmguard
```

Free tools work without credentials. For Pro, store the key in your MCP client’s secret settings under `X-Polar-License-Key`. Keep it out of prompts, shell history and shared settings.

Connect Claude Code to the hosted endpoint.

```bash
claude mcp add --transport http qasmguard https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp
```

For clients using `mcpServers` JSON:

```json
{
  "mcpServers": {
    "qasmguard": {
      "url": "https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp"
    }
  }
}
```

Hosted & discovery links:
- **Live Cloudflare Worker**: `https://qasmguard-mcp.raymond-deoliveira.workers.dev` (MCP endpoint `POST /mcp`, health `GET`/`HEAD /health`, agent summary `GET`/`HEAD /llms.txt`, discovery card `GET`/`HEAD /.well-known/mcp/server-card.json`; free tools run live with zero auth, and metered tools accept x402 v2 Base USDC via PayAI facilitator, Polar Pro license keys, or Bearer API keys, failing closed with HTTP `402`).
- **Live Browser Demo**: [raymonddeoliveira.com/software#qasmguard-example](https://www.raymonddeoliveira.com/software#qasmguard-example) (runs live `q_simulate` against the deployed Worker).
- **Polar Pro License (`$29` one-time, 3 activations)**: [Buy Qasmguard Pro](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?utm_source=github&utm_medium=listing&utm_campaign=qasmguard&utm_content=readme&utm_term=en).
- **Apify Store & Example**: [raydeoliveira/qasmguard-mcp](https://apify.com/raydeoliveira/qasmguard-mcp) · [Bell circuit lint example](https://apify.com/raydeoliveira/qasmguard-mcp/examples/bell-circuit-lint).
- **Live Official MCP Registry & Glama**: [io.github.raydeoliveira/qasmguard (v0.1.0)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fqasmguard/versions/latest) · [Glama Server](https://glama.ai/mcp/servers/raydeoliveira/qasmguard) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/qasmguard).
- **Apify Actor / Standby container**: `FROM node:22-alpine` (`0` `npm install`, non-root `USER node`, port `4321`).

If you added the server with Claude Code, run `claude mcp remove qasmguard`. The hosted example installs nothing locally.

## CLI and MCP Examples

### 1. Local CLI (source checkout)

Run the Bell circuit from the source directory.

```bash
node src/adapters/cli.ts simulate --qasm-file fixtures/bell_qasm2.qasm --shots 1024 --seed 42 --observables ZZ,XX
```

The CLI shows `11=530  00=494` and `ZZ=1  XX=1`. It prints up to eight outcomes in order of frequency. Add `--json` for all counts. With `--shots 0`, this circuit gives probabilities of 0.5 each. For dynamic circuits, zero-shot expectations use one sampled trajectory. The JSON field `expectationTrajectories` records the sample count.

Use `lint --strict --dry-run` to fail a check on warnings or errors. Human diagnostics go to stderr. For structured results, use `--json`.

These commands show the capability manifest and JSON examples.

```bash
node src/adapters/cli.ts --describe --json
printf '%s\n' '{"qasm":"OPENQASM 2.0;\ninclude \"qelib1.inc\";\nqreg q[2];\ncreg c[2];\nh q[0];\ncx q[0],q[1];\nmeasure q -> c;\n","shots":1024,"seed":42,"observables":["ZZ","XX"]}' | node src/adapters/cli.ts simulate --json --input -
node src/adapters/cli.ts simulate --qasm-file fixtures/bell_qasm2.qasm --shots 1024 --seed 42 --observables ZZ,XX --json
node src/adapters/cli.ts route --qasm-file fixtures/bell_qasm2.qasm --preset willow-105 --json
node src/adapters/cli.ts pauli-group --input fixtures/h2_sto3g_pauli.json --json
node src/adapters/cli.ts ftqc --input fixtures/ftqc_willow_100q.json --json
```

Reference fixtures included in `fixtures/`:
- `fixtures/bell_qasm2.qasm` — 2-qubit OpenQASM 2.0 Bell state (`h q[0]; cx q[0],q[1]; measure q -> c;`).
- `fixtures/h2_sto3g_pauli.json` — 5-term H2 STO-3G Pauli Hamiltonian (`strategy: "gc"`, `totalShots: 1000`, reduces 5 terms to 2 commuting groups).
- `fixtures/ftqc_willow_100q.json` — 100-logical-qubit, `1,000,000`-T-gate Willow (`15-to-1-distillation`) FTQC benchmark (`codeDistance: 53`, `totalPhysicalQubits: 104466710`, `factoryCount: 595`, `estimatedRuntimeSeconds: 0.58883`).

### 2. HTTP `402` & stdio MCP Server

Dry-run or start the local HTTP `402` server or stdio MCP server:

```bash
node src/adapters/cli.ts serve-mcp --dry-run --json
API_KEYS_CSV="demo-key" node src/adapters/cli.ts serve-mcp --host 127.0.0.1 --port 0
node src/adapters/cli.ts serve-mcp --stdio
```

### 3. Apify Actor & Standby MCP (source checkout)

Run offline Actor mode against `APIFY_LOCAL_STORAGE_DIR` (create `INPUT.json` first; without it the run exits `2` and writes `ERR_INVALID_INPUT` to `OUTPUT.json`):

```bash
mkdir -p storage/key_value_stores/default
printf '%s\n' '{"tool":"q_lint_qasm","arguments":{"qasm":"OPENQASM 2.0;\ninclude \"qelib1.inc\";\nqreg q[2];\ncreg c[2];\nh q[0];\ncx q[0],q[1];\nmeasure q -> c;\n"}}' > storage/key_value_stores/default/INPUT.json
APIFY_LOCAL_STORAGE_DIR=./storage node src/adapters/apify_main.ts
cat storage/key_value_stores/default/OUTPUT.json
```

Run Standby MCP mode (`PORT=0` for ephemeral bind):

```bash
APIFY_META_ORIGIN=STANDBY ACTOR_WEB_SERVER_PORT=0 node src/adapters/apify_main.ts
```

## Safety & Compute Bounds

- **Stateless `$0` compute**: Zero OS hardware mutation, zero physical QPU driver installation, and zero remote file fetching.
- **Unified `q0_lsb` convention**: Bitstrings (`bitstr[n - 1 - k]`) and Pauli observables (`obs[n - 1 - k]`) consistently address qubit `q[k]`.
- **Fail-closed bounds**: QASM payloads `<= 262,144` bytes, statevector `<= 12` qubits, stabilizer `<= 256` qubits, shots `<= 100,000`, observables `<= 64`, Pauli terms `<= 2,048`, HTTP MCP body `<= 262,144` bytes, JSON-RPC batch `1..64` messages, and strict prototype-chain key rejection (`__proto__`, `constructor`, `prototype`).
- **Fail-closed `402` & deferred x402 settlement**: Authorization runs before tool validation on metered calls; x402 `/settle` executes only after the tool succeeds (`QasmValidationError` never settles or charges).
- **Apify Pay-Per-Event**: Results are pushed to the Dataset before charging; on `APIFY_IS_AT_HOME=1`, `chargeEvents: false` is ignored and runs stop before exceeding `ACTOR_MAX_TOTAL_CHARGE_USD`.

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success (including `--help`, `--version`, `--describe`, `--dry-run`, and `serve-mcp --stdio` EOF) |
| `1` | Runtime error or `--strict` failure (`lint --strict` warnings/errors, `equiv --strict` inequivalent) |
| `2` | CLI usage error or validation error (`QasmValidationError`, malformed JSON, unknown flag) |
| `3` | I/O error or missing/unreadable `--input` / `--qasm-file` path |
| `4` | Domain limit exceeded (`> 12`Q statevector, non-Clifford gate in stabilizer, `> 256`Q, `> preset.qubits`, disconnected topology) |
| `5` | Internal error (or Apify PPE charge rejection / spending limit reached before any call succeeded) |
| `130` | `SIGINT` interrupted |

## License & Support

Proprietary commercial software. Copyright (c) 2026 Raymond de Oliveira. All rights reserved. The commercial licence is `COMMERCIAL_LICENSE.md` in the public GitHub repository, where `LICENSE` is the MIT licence for the documentation, manifests and skill files. Security policy: `SECURITY.md`.
