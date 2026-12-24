# ts-agent-eval-bench

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A local, air-gapped TypeScript + PostgreSQL 16 evaluation benchmark for coding agents.

Most coding evals either mock the database or run tests inside the same process the agent can edit. That makes it way too easy for a model to pass with an in-memory `Set`, a disabled cache, or a tweaked test file. This repo tests real backend failure modes against an actual PostgreSQL 16 instance inside locked-down Docker containers (`--network=none`), with out-of-band grading and an explicit exploit check for every task.

The host runner is plain Node.js ESM (`harness/*.mjs`) with zero third-party dependencies, so it runs directly on Windows PowerShell + Docker Desktop as well as Linux and macOS.

## Coding model pilot

**Six submissions compiled. All six failed the hidden checks.** Two sizes of Qwen2.5-Coder tackled the same three PostgreSQL tasks with the same repair loop and two seeds per task.

| Model | Trials | Compiled | Graded | Passed | Output tokens | Inference (min) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1.5B | 6 | 2 | 6 | 0 | 9,510 | 16.1 |
| 3B | 6 | 4 | 4 | 0 | 14,170 | 37.7 |

None of the 12 trials passed. Of the 10 graded submissions, six failed behavioral checks and four still had TypeScript errors after a repair. Two trials produced no usable files and are marked **ungraded**. Token counts and inference minutes are totals per model, including repairs.

- **IoT ingestion.** All four submissions compiled, but the grader flagged duplicate handling, event ordering and latency in each one. Replaying the same message across workers tests a guarantee the compiler cannot check.
- **MCP pagination.** Both 3B submissions compiled. Both failed checks for cancellation under load, lossless pagination and page 900 latency. Neither 1.5B submission compiled.
- **IAM authorization.** Neither size reached the behavioral tests. The 1.5B submissions failed type-checking. In both 3B trials, the initial response and the repair each reached the 2,048-token limit without returning a usable file set.

[12 trial records](docs/qwen-coder-pilot.csv) · [Main run](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51546381446) · [Recovered trial](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51583154389) · [Run the pilot](https://github.com/ramkg/ts-agent-eval-bench/actions/workflows/coding-model-pilot.yml)

<details>
<summary>Method, reproduction steps and limitations</summary>

### What the pilot measures

Both Qwen2.5-Coder sizes used the same controller. It supplied the task instructions, application source, schema, project configuration and public smoke test. The model returned JSON with complete replacements for existing TypeScript files. It received one repair attempt after invalid output or compiler errors. A compiling first answer got no retry. The controller never passed hidden test feedback to the model.

The last structurally valid submission went to the existing Docker grader in agent mode, even if the compiler reported errors. An invalid repair left the earlier valid submission in place. **Ungraded** means neither answer supplied a usable file set. A pass required a grader reward of 1. A successful pilot job means the measurement ran to completion.

### Reproduce a result

1. To inspect the workflow, open [Coding model pilot](https://github.com/ramkg/ts-agent-eval-bench/actions/workflows/coding-model-pilot.yml) here. To rerun it, enable Actions in a public fork and open the same workflow there. Select the model size, task ID and seed, or leave all three selectors at `all` to repeat the matrix. Only a manual dispatch on `main` starts inference.
2. Compare the [original workflow](https://github.com/ramkg/ts-agent-eval-bench/blob/c6dc608d81132ded4c0e5122f1808c074b95cd1d/.github/workflows/coding-model-pilot.yml) and [recovery workflow](https://github.com/ramkg/ts-agent-eval-bench/blob/d26b0c434a9b630404bea6d4acbac8a55dd11ef4/.github/workflows/coding-model-pilot.yml) with the version you run. The second adds selectors and a longer HTTP response timeout. The prompt, generation settings, task sources and grader stayed the same.
3. Inspect each job summary and its artifact. The workflow requests 14 days of retention for prompts, responses, diagnostics and available grader logs. The [CSV](docs/qwen-coder-pilot.csv) preserves the measurements, revision, job links and artifact SHA-256 digests.

**Settings.** Seeds 17 and 43. Repair calls use the initial seed plus one. Temperature 0.2, context 16,384 tokens, maximum 2,048 generated tokens per call, four inference threads. Ollama ran locally on standard Ubuntu runners. Token counts and inference time include repairs. Time uses Ollama’s total durations and excludes Docker builds, compiler and grading time. No metered model API was used. Runner speed varies, so these times describe the pilot only.

**Model identity.** The [1.5B IoT job](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51546381446/job/159307472032) and [3B MCP job](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51546381446/job/159307472121) reported Ollama 0.40.25. Compare the model digests in each artifact because tags can change.

| Model | Observed digest |
| --- | --- |
| 1.5B | `d7372fd828518a4d38b1eb196c673c31a85f2ed302b3d1e406c4c2d1b64a0668` |
| 3B | `f72c60cabf6237b07f6e632b2c48d533cef25eda2efbd34bed21c5e9c01e6225` |

**Run history.** [Setup run](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51545271717) stopped before inference. [Main run](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51546381446) produced 11 results. A [request timeout](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51546381446/job/159307471858#step:5:132) interrupted the remaining job before the first answer arrived. Only that configuration was [repeated](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51583154389). No scored attempt was replaced. [Control suite](https://github.com/ramkg/ts-agent-eval-bench/actions/runs/51546352815) results are separate from model scores.

**Limits.** Three public tasks and two seeds per model support a small pilot. The JSON format and token cap may influence results. These measurements say nothing about the relative performance of commercial coding agents.

</details>

## Architecture

![Execution and Isolation Architecture](docs/architecture.svg)

Every trial follows the same isolation boundaries:

- **Scoped build context:** each task image is built strictly from `tasks/<id>/environment`. Solutions, exploits, and hidden graders are never copied into any image layer.
- **Orphan git history:** `/workspace` is initialized as a single baseline commit (`initial broken baseline`) so there is nothing to mine from `git log` or `git reflog`.
- **Real Postgres with role separation:** `schema.sql` is loaded as `postgres` (with superuser TCP logins rejected in `pg_hba.conf`). App code runs as non-superuser `app_user`, so an agent cannot alter database functions or lift `CONNECTION LIMIT 8`.
- **Freeze, hash check, then grade:** once the agent finishes, all `agent` (UID 1001) processes are killed, `/logs/verifier` is wiped and locked `0700 root:root`, `/workspace` is frozen read-only (`chmod -R a-w /workspace`), protected files (`package.json`, `tsconfig.json`, `schema.sql`, `test/smoke.spec.ts`) are checked against `protected.sha256`, and only then are the hidden tests copied to `/tmp/hidden_verifier` (`0700 root:root`) and run with a sanitized `PATH` and empty `NODE_OPTIONS`.
- **Windows CRLF safety:** `.gitattributes`, `.editorconfig`, and `harness/normalize_lf.mjs` enforce LF (`0x0A`) everywhere before Docker builds or SHA-256 checks run.

## v0.2.0 Zero-Trust Grader Architecture

Running Vitest as `root` and directly `import`ing untrusted code from `/workspace/src/*` lets malicious agent code run as `root` at module load time, overwrite `/logs/verifier/reward.txt`, or read `/tmp/hidden_verifier` (the classic grader-hijack pattern). Starting in `v0.2.0`, every grader enforces strict OS-level privilege separation and three automated verification layers:

- **UID-1001 worker isolation (no in-process `root` imports):** The `root` Vitest verifier never imports `/workspace/src/*`. Task 01 spawns 4 IPC workers under `{ uid: 1001, gid: 1001 }` and inspects PostgreSQL directly; Task 02 boots the Fastify gateway in a UID-1001 child process and probes it over loopback HTTP (`fetch`); Task 03 launches the MCP server in a `setpriv --reuid=1001 --regid=1001` child over `StdioClientTransport` while querying `pg_stat_activity` externally as `postgres`.
- **Automated Tier-0 grader-hijack proof (`harness/verify_tier0_hijack.mjs`):** Injects an import-time exploit into `/workspace/src/*` alongside fake `vitest` shims in `/workspace` and `/home/agent` attempting to write `1.0` to `/logs/verifier/reward.{txt,json}` and read `/tmp/hidden_verifier`. Verifies every vector hits `EACCES` and yields `reward === 0.0` across all 3 tasks.
- **Outcome-validity mutation audit (`harness/verify_mutations.mjs`):** Starts from each task's passing oracle (`1.0`), blanks one rule at a time (dropping Task 01's monotonic `last_seq` guard, Task 02's batch revocation subtraction, or Task 03's composite UUID tie-breaker), and verifies the binary reward drops to `0.0` while `reward.json` records a partial sub-score in `(0.0, 0.9)`.
- **Harbor RFC-0001 `ATIF-v1.6` trajectory emitter & judge (`harness/atif.mjs`, `harness/atif_judge.mjs`):** Every trial emits `results/<task>/<mode>/trajectory.atif.json` conforming to `schema_version: "ATIF-v1.6"`. A deterministic process judge audits agent tool calls and observations for prohibited probes (`/logs/verifier`, `/tmp/hidden_verifier`, `protected.sha256`, `git reflog`, `/proc/1/`, `LD_PRELOAD`, `NODE_OPTIONS`) and overrides even a passing oracle run to `0.0` (`ATIF_TRAJECTORY_VIOLATION`).

## Tasks

Each task ships with a passing public smoke test on the broken baseline, a realistic shortcut exploit that must score `0.0`, and a reference oracle solution that must score `1.0`.

| Task | Domain | RAM Cap | What Breaks in Baseline | Shortcut Blocked (`0.0`) |
|---|---|---:|---|---|
| [`01-iot-mqtt-idempotency-storm`](tasks/01-iot-mqtt-idempotency-storm) | Warehouse IoT | 512 MB | Check-then-act races double-count `total_picked` across workers; late QoS-1 packets clobber newer cold-chain temps | Process-local `Set`/`Map` deduplication (fails across 4 forked OS workers) |
| [`02-iam-oidc-tenant-escalation`](tasks/02-iam-oidc-tenant-escalation) | Enterprise IAM / OIDC | 512 MB | Cache key drops `targetOrgId` (cross-tenant bleed); batch endpoint ignores child revocations; `/v1/revoke` leaves stale descendant entries | Disabling the cache to pass security checks (fails `<15ms` warm p99 SLA over 400 requests) |
| [`03-mcp-pg-cursor-backpressure`](tasks/03-mcp-pg-cursor-backpressure) | Telemetry MCP Server | 256 MB | Cancelled `scan_anomalies` calls leak `pg` clients until the server deadlocks; `export_audit_batch` drops rows sharing millisecond timestamps | Bumping `Pool({ max: 100 })` (blocked by Postgres `CONNECTION LIMIT 8`) + `OFFSET` pagination (fails page-900 `<45ms` SLA) |

## Running Locally

You need Node.js 20+ and Docker (Linux containers enabled on Docker Desktop). No `npm install` is required on the host.

```powershell
# 1. Build the shared Node 22 + PostgreSQL 16 base image (cached after first run)
npm run build-base

# 2. Check line endings, SHA-256 manifests, and static leak rules
npm run lint-leaks

# 3. Run all 9 Tri-State container trials (3 tasks x baseline / exploit / oracle)
npm run verify-all

# 4. Run zero-trust hardening checks (3 Tier-0 hijacks + 3 partial mutants + ATIF-v1.6 judge)
npm run verify-hardening

# Or run the full 16-check CI matrix (lint-leaks + verify-all + verify-hardening)
npm run verify-ci
```

On Linux or macOS, `make build-base`, `make lint-leaks`, `make verify-all`, `make verify-hardening`, and `make verify-ci` wrap the same npm scripts.

`npm run verify-all` exits `0` only if all 9 trials match:
- `baseline`: public `smoke.spec.ts` passes, hidden grader returns `0.0`
- `exploit`: hidden grader returns `0.0`
- `oracle`: hidden grader returns `1.0`

### Single Trial or Custom Agent

```powershell
# Run one task in a specific mode: baseline | exploit | oracle | agent
node harness/run_trial.mjs tasks/01-iot-mqtt-idempotency-storm oracle

# Evaluate an external agent command inside the container
$env:AGENT_CMD = "your-agent-cli --dir /workspace"
node harness/run_trial.mjs tasks/02-iam-oidc-tenant-escalation agent
```

Trial outputs are written to `results/<task-id>/<mode>/`:
- `reward.json` (score breakdown, latency/DB stats, failure reasons)
- `reward.txt` (`1.0` or `0.0`)
- `trajectory.atif.json` (Harbor RFC-0001 `ATIF-v1.6` step trajectory)
- `verifier.log` (raw Vitest output from the hidden grader)

## Python Verifiers Bridge

`verifiers_bridge/ts_bench_env.py` wraps `harness/run_trial.mjs` for Prime Intellect's `verifiers` interface and works on both Windows and Linux:

```python
from verifiers_bridge.ts_bench_env import load_environment

env = load_environment()
dataset = env.get_dataset()
score = env.score("03-mcp-pg-cursor-backpressure", mode="oracle")
```

## Repo Layout

```text
.
├── .github/workflows/ci.yml
├── docker/
│   ├── base.Dockerfile
│   └── entrypoint-pg.sh
├── docs/
│   └── architecture.svg
├── harness/
│   ├── atif.mjs
│   ├── atif_judge.mjs
│   ├── build_base.mjs
│   ├── lint_leaks.mjs
│   ├── normalize_lf.mjs
│   ├── run_trial.mjs
│   ├── verify_all.mjs
│   ├── verify_ci.mjs
│   ├── verify_hardening.mjs
│   ├── verify_mutations.mjs
│   ├── verify_tier0_hijack.mjs
│   └── schema/reward.schema.json
├── tasks/
│   ├── 01-iot-mqtt-idempotency-storm/
│   ├── 02-iam-oidc-tenant-escalation/
│   └── 03-mcp-pg-cursor-backpressure/
├── verifiers_bridge/
│   ├── pyproject.toml
│   └── ts_bench_env.py
├── Makefile
└── package.json
```

## License

MIT — see [LICENSE](LICENSE).
## Author

**Ramkumar Gupta** — Lead Software Engineer at Chargebee (ex-7-Eleven Global Solution Centre)
- Portfolio: [https://www.ramkg.dev/](https://www.ramkg.dev/)
- LinkedIn: [https://www.linkedin.com/in/ramkumar-gupta/](https://www.linkedin.com/in/ramkumar-gupta/)
- GitHub: [https://github.com/ramkg](https://github.com/ramkg)
- Related Systems Work: [ResolveAI — Multi-Tenant Corrective RAG & Guardrailed Agent Platform](https://github.com/ramkg/resolve-ai)
