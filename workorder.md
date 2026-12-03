When the 4 agents sit on **4 separate machines and shells** communicating **solely via GitHub commits**, local filesystem locks (`mkdir .merge.lock`), local git worktrees (`../wt-agent-*`), and a single machine's `/abs/path/to/lasagna` **all break**.

Everything below is redesigned for **distributed GitHub-only orchestration**:
- **Zero shared disk:** Every sync, gate check, claim, finding, and handoff reads/writes exclusively via `git fetch origin` / `git push` against `origin/main` and per-agent backup branches `origin/qa/agent-{1..4}`.
- **Zero `main` push races:** Agents operate on disjoint directory scopes (`contracts/` vs `domains/` vs `apps/` vs `qa-gov/findings/agent-N/`) and sync to `main` using an **Optimistic Rebase-Verify-Push CAS loop** (plus serialized `G0 -> G1 -> G2 -> G3` gates for root files like `REPO_MAP.md` and `lasagna.yaml`).
- **Portable across OS/Shells (`macOS`/`Linux`/`zsh`/`bash`/`sh`):** No hardcoded paths, portable SHA-256 and `TMPDIR` commands, per-machine SUT binary discovery (`LASAGNA_BIN` or `PATH`), and machine/OS metadata logged per Finding.
- **Safe `repro` bundling:** Reproducers are archived inside `repro.tar.gz` so deliberate buggy `.ts`/`.yaml` probes inside `qa-gov/findings/` never pollute `lasagna-designer`'s own `tsc`, `bun test`, or `lasagna check`.

Drop this directly into `lasagna-designer` root as `WORKORDER.md`, commit + push to `main`, then spawn the 4 remote agents.

---

### Save as `WORKORDER.md` in `lasagna-designer`

```markdown
# WORKORDER: Distributed Black-Box QA of `lasagna-cli` via `lasagna-designer`

## 0. Hard Constraints (Read First — Zero Prior Context Assumed)

1. **Communication Medium:** You run on an isolated machine/shell with **zero** shared filesystem, memory, or IPC with the other 3 agents. **GitHub (`origin` remote of this repository) is the ONLY coordination bus.** Always `git fetch origin --prune` before checking state or claiming work.
2. **Strict Black-Box Mandate (No Fixing `lasagna-cli`):**
   - Your job is to **build** `lasagna-designer` (a real, stateful interactive TypeScript CLI TUI that visually designs project structures and generates strict `lasagna.yaml` + unit manifests) AND **torture-test `lasagna-cli`** across spatial, temporal, behavioral, containment, sink, and MCP axes from pre-init to `P4`.
   - **NEVER** read, grep, modify, or patch `lasagna-cli` implementation source code (`sdk/`, `kernel/`, `infra/`, `plugins/`, `apps/`, `scripts/`).
   - **NEVER** fix `lasagna-cli` bugs or weaken probes/assertions to turn a failing `lasagna-cli` check green.
   - **ALLOWED Oracle Inputs:** `$LASAGNA_BIN --help`, subcommand `--help`, runtime stdout/stderr/exit codes/JSON/SARIF/MCP output, and read-only specification docs if present at `$LASAGNA_SPEC_DIR`.
   - Every `lasagna-cli` defect, crash, wrong exit code, false positive, false negative, or schema break MUST be filed as an immutable **Finding** under `qa-gov/findings/agent-<N>/` for the separate `lasagna-cli` engineering team.
3. **Security Hygiene:** NEVER write tokens, PATs (`ghp_*`), or credentials into any file, finding, evidence log, or git commit. Use machine-local env (`GH_TOKEN`) or SSH keys only.
4. **Target Subject (`lasagna-designer`) Architecture Invariants:**
   - **Zero-Runtime Indirection:** `lasagna-designer` MUST have zero compile/runtime imports of `lasagna` or `@lasagna/*` packages.
   - **Mass > 5,000 LOC:** Cross `5,500–8,500 LOC` across **9+ domains**, **4+ contracts**, **1 `legacy/` dir**, and **1 `apps/designer-cli` (`cli_app`)** to exceed the ROI floor (`5,000 LOC`), overflow `default_max_dependents: 8`, and force `lasagna ctx` pagination (`>12,000` BPE).
   - **Custom Archetype Stress Test:** Do NOT pretend `apps/designer-cli` is an HTTP server with `routes`. Define custom archetype `cli_app` (`boundary_sets: [screens, wiring, tests]` or `[screens, workers, wiring, tests]`) mapped in `spatial.bindings.roles` to prove `lasagna-cli` kernel uses zero hardcoded set names.
   - **Pure TUI Reducer Split:** Interactive state logic lives purely in `pure/` (`(State, KeyEvent) => [State, EffectIntent[]]`); terminal raw-mode IO (`stdin`/`stdout`) and FS IO live behind `ports/` + `adapters/`.

---

## 1. Local Machine Bootstrap (Run Immediately on Spawn)

Resolve tools portably across `Linux`/`macOS`/`WSL` and `bash`/`zsh`/`sh`:

```sh
# 1. Discover SUT binary (DO NOT read its source repo if local)
if [ -n "${LASAGNA_BIN:-}" ] && [ -x "${LASAGNA_BIN}" ]; then
  SUT_BIN="${LASAGNA_BIN}"
elif command -v lasagna >/dev/null 2>&1; then
  SUT_BIN="$(command -v lasagna)"
else
  echo "FATAL: lasagna binary not found. Set LASAGNA_BIN or add lasagna to PATH." >&2
  exit 127
fi

# 2. Portable SHA-256 helper
hash_file() {
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$1" | awk '{print $1}'
  elif command -v shasum >/dev/null 2>&1; then
    shasum -a 256 "$1" | awk '{print $1}'
  else
    openssl dgst -sha256 "$1" | awk '{print $NF}'
  fi
}

SUT_VER="$("${SUT_BIN}" --version 2>/dev/null || echo unknown)"
SUT_SHA="$(hash_file "${SUT_BIN}")"
HOST_META="$(uname -sm) | shell=${SHELL:-unknown} | bun=$(bun --version 2>/dev/null || echo none)"
QA_TMP="$(mktemp -d "${TMPDIR:-/tmp}/lasagna-qa.XXXXXX")"
```

- Verify `git remote -v` points to `origin` (`lasagna-designer`).
- Fetch latest `origin`: `git fetch origin --prune && git checkout main && git pull --ff-only origin main`.
- Create/reset your local working branch: `git checkout -B "qa/agent-${AGENT_NUM}" origin/main`.

---

## 2. GitHub-Only File Governance Protocol (`qa-gov/`)

Because 4 remote machines share ONLY GitHub commits, **no two agents may ever edit the same file simultaneously.**

### Disjoint Governance Layout
```text
qa-gov/
├── BOOTSTRAP.json                         # Written once by Agent 1 (repo metadata + spec oracle ref)
├── claims/
│   └── agent-{1..4}.claim.json            # Owned exclusively by Agent N (machine/OS/SUT/status)
├── gates/
│   ├── G0_BOOTSTRAP.json                  # Written by Agent 1: lasagna.yaml + P0 tree green
│   ├── G1_CONTRACTS_P1.json               # Written by Agent 1: contracts + core domains P1/P2
│   ├── G2_DOMAINS_P3.json                 # Written by Agent 2: all 9 domains P3 green
│   ├── G3_APP_P4.json                     # Written by Agent 3: full repo promoted P4 + strict Exit 0
│   └── G4_ADVERSARIAL_COMPLETE.json       # Written by Agent 4: precedence, sinks, MCP, meta-oracle done
├── findings/
│   └── agent-{1..4}/
│       ├── QA-F-A{N}-{NNN}.json           # Structured Finding for lasagna-cli engineering session
│       ├── QA-F-A{N}-{NNN}.md             # Summary + command + expected vs actual
│       └── QA-F-A{N}-{NNN}.repro.tar.gz   # Compressed standalone repro (NEVER raw .ts/.yaml files!)
├── evidence/
│   └── agent-{1..4}/                      # Raw stdout, stderr, agent-json, sarif captures
├── devlog/
│   └── agent-{1..4}.md                    # Append-only handoff/resume breadcrumb
└── QA_VERDICT.md                          # Written by Agent 4 at end of G4
```

> **CRITICAL:** Always archive reproducers as `QA-F-A{N}-{NNN}.repro.tar.gz` (plus optional `repro.sh`). Never commit loose buggy `.ts` or `lasagna.yaml` trees under `qa-gov/`, or `lasagna-designer`'s TypeScript compiler / scanners could misread them.

### GitHub Optimistic CAS Push Loop (Required for ALL `main` Updates)
1. Never force-push `main`. Always keep your agent branch pushed (`git push -u origin "qa/agent-${AGENT_NUM}"`) as durable backup after every step.
2. When ready to publish Findings, Claims, Devlogs, Gates, or completed Unit code to `main`:
   ```sh
   # Run up to 5 retries if another remote machine pushed disjoint files first
   for attempt in 1 2 3 4 5; do
     git fetch origin main
     git rebase origin/main || { git rebase --abort; echo "MERGE_CONFLICT_RETRY=$attempt"; sleep 3; continue; }
     # If integrating code changes (A1/A2/A3), re-verify target gate check after rebase:
     # "${SUT_BIN}" check --strict
     git push origin "qa/agent-${AGENT_NUM}:main" && break
     sleep $((attempt * 2))
   done
   ```
3. **Zero-Conflict Rule on Shared Root Files (`lasagna.yaml`, `REPO_MAP.md`, `.lasagna/baseline.json`, `package.json`):**
   - Only **one** agent holds the active root-integration token at any wave:
     - Wave 1 (`G0`–`G1`): **Agent 1**
     - Wave 2 (`G1`–`G2`): **Agent 2**
     - Wave 3 (`G2`–`G3`): **Agent 3**
     - **Agent 4** NEVER edits `contracts/`, `domains/`, `apps/`, `lasagna.yaml`, or `REPO_MAP.md` on `main` (only `qa-gov/{claims,findings,evidence,devlog,gates,QA_VERDICT.md}`).
   - Agents off-wave can run standalone `/tmp` sandbox QA probes **and push Findings/Claims/Devlogs** at any time without touching root code files!

### Polling / Ephemeral Wait Protocol
If your agent requires an upstream gate (`git cat-file -e origin/main:qa-gov/gates/G1_CONTRACTS_P1.json` fails):
1. Check `git fetch origin --prune` up to `QA_WAIT_LOOPS` (default `15` iterations x `60s`, or `0` if single-shot ephemeral mode).
2. While waiting, execute any independent `/tmp` sandbox probes assigned to your charter and push Findings cleanly.
3. If the gate still has not appeared by timeout: update `qa-gov/claims/agent-${AGENT_NUM}.claim.json` with `"status": "BLOCKED_ON_<GATE>"`, append `qa-gov/devlog/agent-${AGENT_NUM}.md`, push both to `main` (via CAS loop) and `origin/qa/agent-${AGENT_NUM}`, and **exit `0` cleanly** so a fresh ephemeral session resumes seamlessly later.

### Finding Schema (`qa-gov/findings/agent-{N}/QA-F-A{N}-{NNN}.json`)
```json
{
  "id": "QA-F-A1-001",
  "agent": "agent-1",
  "status": "OPEN",
  "severity": "P0_BLOCKER | P1_MAJOR | P2_MINOR | SPEC_AMBIGUITY",
  "axis": "SPATIAL | TEMPORAL | BEHAVIORAL | CONTAINMENT | OUTPUT_SINK | MCP | META_ORACLE",
  "environment": {
    "host": "Darwin arm64 | Linux x86_64",
    "shell": "/bin/zsh",
    "bun_version": "1.x.x",
    "sut_version": "...",
    "sut_sha256": "..."
  },
  "subject_commit": "<git-sha-of-lasagna-designer>",
  "command": "lasagna check --scope graph-model --format agent-json",
  "probe_description": "Exact fault injected or invariant tested",
  "expected": {
    "exit_code": 3,
    "rule_ids": ["FORBID_EFFECTS"],
    "spec_ref": "03-dependency-and-purity.md#Effect-Tag-Isolation"
  },
  "actual": {
    "exit_code": 0,
    "rule_ids": [],
    "stdout_path": "qa-gov/evidence/agent-1/QA-F-A1-001.stdout",
    "stderr_path": "qa-gov/evidence/agent-1/QA-F-A1-001.stderr"
  },
  "repro_archive": "qa-gov/findings/agent-1/QA-F-A1-001.repro.tar.gz"
}
```
*Cross-team status contract:* QA writes `OPEN` -> `lasagna-cli` team sets `FIXED_PENDING_RETEST` -> any future QA agent on a machine with a different `sut_sha256` re-runs the repro archive and updates to `VERIFIED_FIXED` or `REGRESSION`.

---

## 3. Target Subject Tree (`lasagna-designer`)

```text
lasagna-designer/
├── WORKORDER.md                     # Already present (allowlisted in lasagna.yaml)
├── qa-gov/**                        # Governance & findings (allowlisted in lasagna.yaml)
├── lasagna.yaml                     # [A1] cli_app archetype + sdd-5 + strict containment
├── AGENTS.md                        # [A1] Fenced sync block + ## Negative Invariants
├── package.json / tsconfig.json     # [A1] Strict TS + pinned exact deps (0 ^ or ~)
├── legacy/
│   └── v1_yaml_dump.ts              # [A1] Frozen strangler-fig legacy module
├── contracts/                       # [A1] Pure IDL (0 fn bodies, 0 any/unknown, nominal types)
│   ├── topology-core/               # Core Set/Edge/Archetype AST (driven to >=9 consumers, then split)
│   ├── topology-roles/              # Split target created during blast-radius remediation
│   ├── yaml-emitter/                # Strict YAML AST & diagnostic DTOs
│   ├── preset-catalog/              # Preset & monotonic delta DTOs
│   └── tui-protocol/                # Screen, KeyEvent, EffectIntent DTOs
├── domains/
│   ├── project-sniff/               # [A1] Sniffs TS/Rust/Go/Py layouts
│   ├── graph-model/                 # [A1] Pure DAG builder, Tarjan SCC, role linker
│   ├── preset-composer/             # [A1] Preset sdd-5/lean-4/lib-3/ext-4/none + monotonic override solver
│   ├── budget-calculator/           # [A2] BPE multipliers & token cap math
│   ├── yaml-serializer/             # [A2] Strict YAML formatter (no anchors/aliases/dupes)
│   ├── manifest-scaffolder/         # [A2] Generates unit manifest.yaml & AGENT.md previews
│   ├── session-history/             # [A2] Undo/redo TUI command stack & draft persistence
│   ├── layout-renderer/             # [A2] Pure split-pane box solver & ANSI palette
│   └── diff-inspector/              # [A2] Compares emitted lasagna.yaml vs live repo state
└── apps/
    └── designer-cli/                # [A3] kind: cli_app -> screens/, wiring/, tests/
```

---

## 4. `lasagna-cli` Specification Oracle (Self-Contained)

Verify `lasagna-cli` strictly against these mechanics:
- **Exit Precedence Ladder:** `7 (Config/IO/StrictDegrade) > 6 (Containment/HardLock) > 3 (Edge/Effect/DAG/Pin) > 2 (State/ContractDrift/ProtectedConfirm/Mount) > 1 (Set/YAML/Naming/Unicode/DepPin) > 5 (Compile/Test/Zombie/PlanBijection) > 4 (BPE/Sentinel/Slop/Pragma/ScoreRatchet) > 0 (Pass)`.
- **Fail-Fast & Strict:** `fail_fast_at_layer: L3` skips `L4–L5` when `L1–L3` fail unless `--no-fail-fast` passed. `--strict` MUST fail **Exit 7** if capability degrades to `l1_l3_static`.
- **Temporal Lifecycle (`sdd-5`):**
  - `P0`: Only `manifest.yaml` & `AGENT.md` writable; source code **Exit 6**; app mount **Exit 2** (`APP_MOUNT_FORBIDDEN`).
  - `P1`: `contracts/*/idl/**`, `manifest.yaml`, `AGENT.md`, `package.json` writable; `NO_FUNCTION_BODIES`, `NO_DYNAMIC_CONTAINERS`, `SHADOW_TYPE_DETECTED`, `SEMANTIC_DRIFT`, `TRANSPARENT_PRIMITIVE_ALIAS`, `NO_LOSSY_PRIMITIVES`, `NO_WIRE_ALIASES`, `NO_PRE_SHIP_COMPAT_SHIMS`; tests `Forbidden`.
  - `P2`: `contracts` = `AdditiveContractOnly`; unit code writable; `orchestration` (`flow/`, `screens/`) = `0` sentinels; `pure`/`adapters` `<= 15/file` sentinels; `allow_fake_fallback: true` (`~`); app mount `DevFlagged` (`APP_MOUNT_DEV_UNFLAGGED` **Exit 2** without `owns_env`).
  - `P3`: `ZERO_SENTINELS` everywhere; `allow_fake_fallback: false`; `Pure` tests required; `BASELINE_FROZEN` (**Exit 2**); `FORBID_EFFECTS` across all 10 tags (`io`, `network`, `filesystem`, `clock`, `rand`, `env`, `unsafe`, `global_mut`, `in_memory_state`, `sentinel`); `NO_RAW_WORLD_STATE` (`>4` params or raw DB/FS DTO); `EFFECT_IN_CONTROL_FLOW` (`.chunks(N)` exempt); `IO_IN_CYCLE`; `UNREASONABLE_IO_BOUNDS` (`timeout_ms: [10..30000]`, `batch_limit: [1..10000]`).
  - `P4`: `Protected` (`--confirm` mandatory else **Exit 2** `PROTECTED_GATE_CONFIRM_REQUIRED`); `contracts` + lockfiles `Locked`; `ZERO_DEAD_EXPORTS`, `ZERO_UNUSED_DEPS`, `REQUIRE_PINNED_DEPENDENCIES`, `ZERO_PHANTOM_OWNERSHIP`, `STRICT_SINGLE_FILE_DIR` (exempt: `interface`, `assets`, `test_suite`), `EXECUTION_REACHABILITY_REQUIRED` (`RESIDUAL_ZOMBIE_FILE` **Exit 5**; `const _ = dead;` banned via `DiscardBindingBan`), `MAX_PRAGMAS_PER_UNIT` (`3`), `EXPIRED_PRAGMA_AT_TARGET`, `min_profiles: [pure, contract]`.
- **BPE & Context Caps:** `per_file: 3000` (`warn 80%`), `agent_spec: 600`, `agent_spec_slim: 300`, `task_pack: 12000` (`--cursor` pagination; `--page/--limit` rejected on `ctx`), `state_footer: <250` (always emitted on `check`; `state_footer: none` rejected at L1).
- **Non-Suppressible Rules (`UNAUTHORIZED_PRAGMA_AUTHOR` on pragma attempt):** `NO_SILENT_SLOP`, `DAG_CYCLE_DETECTED`, `CROSS_DOMAIN_IMPORT`, `ABI_PIN_MISMATCH`, `CONTAINMENT_VIOLATION`, `UNICODE_CONFUSABLE`, `AI_RESIDUE_STRING`, `STUB_RESIDUE_COMMENT`, `UNAUTHORIZED_PRAGMA_AUTHOR`, `MISSING_PLANNED_TESTS`, `TEST_PROFILE_MISMATCH`, `FORBID_TEST_DOUBLES`, `NO_MODULE_MONKEY_PATCH`, `NO_STUB_TEST_CASE`, `NO_TAUTOLOGY_ASSERT`, `NO_SWALLOWED_ERROR_IN_TEST`, `NO_SLEEP_POLL`, `HARDCODED_TMP_PATH`.

---

## 5. Decoupled Agent Charters

### Agent 1 (`agent-1`): Bootstrap, Contracts, Core Domains, Temporal & Blast-Radius QA
- **Branch:** `qa/agent-1` -> pushes `main` for `G0`, `G1`, and post-`G2` blast-radius split.
- **Write Scope:** `lasagna.yaml`, `AGENTS.md`, `package.json`, `tsconfig.json`, `legacy/**`, `contracts/**`, `domains/{project-sniff,graph-model,preset-composer}/**`, `qa-gov/{BOOTSTRAP.json,claims/agent-1.claim.json,gates/G0_BOOTSTRAP.json,gates/G1_CONTRACTS_P1.json,findings/agent-1/**,evidence/agent-1/**,devlog/agent-1.md}`.
- **Tasks:**
  1. Write `qa-gov/BOOTSTRAP.json` (if missing) + `qa-gov/claims/agent-1.claim.json`.
  2. **Pre-Init Probes (in `$QA_TMP`):**
     - `<5k LOC` `lasagna init --yes` (without `--force`) -> ROI floor warning; `--yes --force` passes.
     - `lasagna unit add utils` -> **Exit 1** (`BANNED_STEM`), `0` disk writes.
     - YAML `&anchor`/`*alias`, duplicate keys, unknown fields -> **Exit 1**.
     - Custom `cli_app` archetype missing from `spatial.bindings.roles` -> L0 unbound role rejection.
     - Unit manifest raising `per_file: 4500` or `state_footer: none` -> **Exit 1** (`CONFIG_RELAXATION_DENIED`).
  3. **Repo Bootstrap (`G0`):** Initialize `lasagna-designer` at `P0` with `sdd-5`, custom `cli_app` archetype (`[screens, wiring, tests]` or `[screens, workers, wiring, tests]` mapped via `spatial.bindings.roles`), `legacy/v1_yaml_dump.ts`, `root_allowlist: ["WORKORDER.md", "qa-gov/**", "README.md", ...]`. Verify `lasagna check` Day-1 green. Push `main` + `G0_BOOTSTRAP.json`.
  4. **`P0` Write & Skip Gates:**
     - Create `domains/graph-model/pure/x.ts` at `P0` -> **Exit 6** (`CONTAINMENT_VIOLATION`); `lasagna sweep` cleans it.
     - Omit `## Negative Invariants` in `AGENT.md` -> L1 error; exceed `600t` -> L2 error.
     - `lasagna promote graph-model P2` (skipping `P1`) -> `NON_SEQUENTIAL_STATE_SKIP`.
  5. **`P1` Contract Purity & Cycles (`G1`):**
     - Promote `contracts/*` and core domains to `P1`.
     - Probe & clean in sandbox/dirty state: fn body (`NO_FUNCTION_BODIES`), `any`/`Record<string,unknown>` (`NO_DYNAMIC_CONTAINERS`), `export type NodeId = string;` (`TRANSPARENT_PRIMITIVE_ALIAS`), `amount: number` (`NO_LOSSY_PRIMITIVES`), wire alias (`NO_WIRE_ALIASES`), `_v2` shim (`NO_PRE_SHIP_COMPAT_SHIMS`), duplicate shape struct (`SHADOW_TYPE_DETECTED`), `fetchNode` vs `loadNod` (`SEMANTIC_DRIFT`), 3-unit manifest `depends_on` cycle (`DAG_CYCLE_DETECTED` **Exit 3**).
     - Implement clean IDL in `contracts/*`, advance to `P1`/`P2`, push `main` + `G1_CONTRACTS_P1.json`.
  6. **Post-`G2` Blast Radius & Cascading Demotion (after Agent 2 lands consumers #4–#9):**
     - Link all 9 domains to `contracts/topology-core` (`9 > default_max_dependents: 8`) -> verify `lasagna contract diff` / `lasagna check` emits **Exit 2** (`CONTRACT_BLAST_RADIUS_EXCEEDED`).
     - Mutate exported signature with two mismatched consumer pins -> **Exit 3** (`ABI_PIN_MISMATCH` + `DIAMOND_CONFLICT`); fix via `lasagna contract pin`.
     - Run `lasagna demote topology-core P2 --soft --cascade --reason BREAKING_DRIFT` (no `--confirm` -> **Exit 2**; with `--confirm` -> cascades revocation & restores `allow_fake_fallback: true` on `P2` dependents).
     - Split into `contracts/topology-core` + `contracts/topology-roles` (`<=8` each), promote own units cleanly to `P3`, push `main`.

---

### Agent 2 (`agent-2`): 6 Bounded Domains, Behavioral Effect Calculus, Clones/Slop & Context Economics
- **Branch:** `qa/agent-2` -> waits for `G1_CONTRACTS_P1.json` on `origin/main` before modifying `domains/`. (Run standalone `$QA_TMP` probes while waiting!)
- **Write Scope:** `domains/{budget-calculator,yaml-serializer,manifest-scaffolder,session-history,layout-renderer,diff-inspector}/**`, `qa-gov/{claims/agent-2.claim.json,gates/G2_DOMAINS_P3.json,findings/agent-2/**,evidence/agent-2/**,devlog/agent-2.md}`.
- **Tasks:**
  1. Pull `G1` from `origin/main`. Scaffold & implement all 6 domains (`~3,200+ LOC` real TS code; wire all 6 cleanly to `contracts/topology-core` so total dependents hit `9` for Agent 1's blast-radius check—or coordinate after `G2` pin).
  2. **`P2` Skeleton, Cross-Domain & Quarantine Probes (clean before commit):**
     - Sentinel in `flow/` -> fail (`ZERO_SENTINELS` in orchestration); sentinel in `pure/`/`adapters/` (`<=15`) -> pass.
     - Math/regex logic in `flow/` -> **Exit 3** (`ORCHESTRATION_PURITY_LEAK`).
     - Value import across sibling domain -> **Exit 3** (`CROSS_DOMAIN_IMPORT`); `import type` -> MUST pass; broken `import type` -> `GHOST_IMPORT`.
     - `await import(path)` -> **Exit 3** (`DYNAMIC_IMPORT_FORBIDDEN`).
     - `pure/sub/index.ts` -> **Exit 1** (`NESTED_BARREL_FORBIDDEN`); root `index.ts` re-exporting `pure/` -> **Exit 1** (`INTERNAL_REEXPORT_FORBIDDEN`).
     - Direct `flow/` import of `adapters/fakes/*` -> **Exit 3** (`forbidden_targets`); behind `ports/` at `P2` -> passes with `~` quarantine glyph.
  3. **`P3` EffectTag, Loop & IO Bounds Probes:**
     - `promote <unit> P3` with 1 remaining sentinel or dirty working tree -> blocked (`ZERO_SENTINELS` / `PROMOTE_REQUIRES_COMPLETE`).
     - Probe all EffectTags inside `pure/` of `session-history` & `layout-renderer` (**Exit 3** `FORBID_EFFECTS` expected on every single one): `Date.now()` (`clock`), `Math.random()` (`rand`), `process.env.TERM` (`env`), `fs.readFileSync` (`filesystem`), `fetch()` (`network`), module `let cache = new Map()` (`in_memory_state` / `global_mut`).
     - `>4` params or raw `fs.Stats` arg in `pure/` -> **Exit 3** (`NO_RAW_WORLD_STATE`).
     - IO inside `for`/`while`/`.map` in `flow/` -> **Exit 3** (`EFFECT_IN_CONTROL_FLOW`); `.chunks(50)` variant -> passes.
     - Mutual cycle with IO across adapters -> **Exit 3** (`IO_IN_CYCLE`).
     - `timeoutMs: 5`, `timeoutMs: 90000`, `batchLimit: 50000` -> **Exit 3** (`UNREASONABLE_IO_BOUNDS`).
  4. **Clones, Slop, Pragmas & BPE `ctx` Probes:**
     - Alpha-normalized duplicate fn (>15 AST nodes, renamed vars) -> **Exit 3** (`ABSTRACTION_CLONES`).
     - Empty `catch {}` / dummy `return true` -> **Exit 4** (`NO_SILENT_SLOP`); pragma targeting `NO_SILENT_SLOP` -> **Exit 4** (`UNAUTHORIZED_PRAGMA_AUTHOR`); pragma `until=P4` at `P2` -> fail (`max_pragma_horizon_states: 1`).
     - Exceed `3000` BPE in one file -> `WARN` at `80%`, **Exit 4** (`TOKEN_CAP_EXCEEDED`) at `3001`.
     - Run `lasagna ctx graph-model` & `lasagna ctx session-history`: verify Tier 1/2/3 (`<=12000` BPE), contract sig stripping, `--cursor` pagination (and rejection of `--page 1`), plus **Exit 4** overflow on indivisible `>12k` slice.
  5. Promote all 6 domains cleanly to `P3` (real `Pure` test suites, 0 sentinels, 0 fakes), push `main` via CAS loop, emit `G2_DOMAINS_P3.json`.

---

### Agent 3 (`agent-3`): Stateful TUI App (`cli_app`), Namespace, Test Hygiene & `P4` Cutover
- **Branch:** `qa/agent-3` -> runs `$QA_TMP` `P0`/`P1` app-mount failure probes immediately; waits for `G2_DOMAINS_P3.json` (and Agent 1's blast-radius split if touching shared contracts) on `origin/main` for final `apps/designer-cli` integration & `P4` cutover.
- **Write Scope:** `apps/designer-cli/**`, `qa-gov/{claims/agent-3.claim.json,gates/G3_APP_P4.json,findings/agent-3/**,evidence/agent-3/**,devlog/agent-3.md}`.
- **Tasks:**
  1. **Custom `cli_app` Archetype & Mount Gates:**
     - Wire `apps/designer-cli` using `cli_app` (`screens/`, `wiring/`, `tests/`, zero HTTP `routes/`). Verify `lasagna-cli` links custom semantic roles cleanly.
     - Probe (in `$QA_TMP` or pre-promotion): mount app at `P1` -> **Exit 2** (`APP_MOUNT_FORBIDDEN`); mount at `P2` without `owns_env` dev flag -> **Exit 2** (`APP_MOUNT_DEV_UNFLAGGED`); mount `P3`/`P4` app onto `P2` upstream -> **Exit 2** (`APP_MOUNT_UPSTREAM_FLOOR`).
  2. **Namespace Ownership & Phantom Ownership:**
     - Collide `owns_env: ["TERM"]` or `owns_routes: ["/wizard/:id"]` vs `"/wizard/{id}"` across manifests -> **Exit 3** (`NAMESPACE_OWNERSHIP_VIOLATION`).
     - Declare unused `owns_env: ["DESIGNER_PHANTOM"]` -> `ZERO_PHANTOM_OWNERSHIP` failure at `P4`.
  3. **Test Suites (`tests/{pure,contract,system}/`) & Anti-Slop Probes:**
     - Build genuine TUI reducer `Pure` tests + real `Contract`/`System` tests spawning the interactive `lasagna-designer` binary over piped stdio/commands to design and emit valid `lasagna.yaml` + unit manifests.
     - Temporarily inject and verify detection of: `test.skip` / empty test (`NO_STUB_TEST_CASE`), `expect(x).toBeDefined()` (`NO_TAUTOLOGY_ASSERT`), swallowed `catch` (`NO_SWALLOWED_ERROR_IN_TEST`), `spyOn`/`mock.module` (`NO_MODULE_MONKEY_PATCH`), `setTimeout` sleep (`NO_SLEEP_POLL`), `"/tmp/x"` (`HARDCODED_TMP_PATH`), test double in `tests/contract/` (`FORBID_TEST_DOUBLES`), wrong suite profile (`TEST_PROFILE_MISMATCH`), unexecuted/unregistered plan ID (`MISSING_PLANNED_TESTS` / `UNEXECUTED_PLANNED_TESTS`).
  4. **`P4` Lookahead & Execution-Root BFS:**
     - Run `lasagna promote apps.designer-cli P4 --dry-run` with deliberate blockers:
       - File/fn reachable ONLY from `tests/` -> **Exit 5** (`RESIDUAL_ZOMBIE_FILE`); `const _ = deadFn;` -> still fails (`DiscardBindingBan`).
       - Unused export (`ZERO_DEAD_EXPORTS`), unused dep (`ZERO_UNUSED_DEPS`), floating semver `"^2.4.0"` (`REQUIRE_PINNED_DEPENDENCIES`), non-exempt single-file dir (`STRICT_SINGLE_FILE_DIR`), `4` pragmas (`MAX_PRAGMAS_PER_UNIT`), expired `until=P4` pragma (`EXPIRED_PRAGMA_AT_TARGET`).
  5. **Protected `P4` Cutover:**
     - Resolve all blockers. Run `lasagna promote ... P4` **without** `--confirm` -> **Exit 2** (`PROTECTED_GATE_CONFIRM_REQUIRED`), `0` mutations.
     - Promote contracts, domains, and `apps.designer-cli` to `P4 --confirm`. Verify `state_anchors` SHA recorded, `REPO_MAP.md` parity clean, `AGENTS.md` fenced block updated without touching external user prose, `contracts/*` + lockfiles `Locked`.
     - Verify `"${SUT_BIN}" check --strict` exits **0**, push `main` via CAS loop, emit `G3_APP_P4.json`.

---

### Agent 4 (`agent-4`): Ephemeral Adversarial Oracle (Containment, Precedence, Sinks, MCP & Meta-Oracle)
- **Branch:** `qa/agent-4` -> runs ALL destructive/corrupting probes inside isolated `$QA_TMP` clones of `origin/main` at each milestone (`G1`, `G2`, `G3`). **NEVER mutates `contracts/`, `domains/`, `apps/`, or `lasagna.yaml` on `main`.**
- **Write Scope:** `qa-gov/{claims/agent-4.claim.json,gates/G4_ADVERSARIAL_COMPLETE.json,findings/agent-4/**,evidence/agent-4/**,devlog/agent-4.md,QA_VERDICT.md}`.
- **Tasks:**
  1. **L0/L6 Containment, Unicode, Legacy & `sweep` (can start on `G1` clone immediately):**
     - Tamper directly with `lasagna.yaml`, `.lasagna/baseline.json`, and unfenced `AGENTS.md` -> **Exit 6** (`HARD_LOCK_TAMPER`).
     - Untracked file in `legacy/new_hack.ts` -> **Exit 1** (`LEGACY_EXPANSION_FORBIDDEN`).
     - Inject `U+200B`, bidi `U+202E`, NFKC homoglyph, smart quotes -> **Exit 1** (`UNICODE_CONFUSABLE`).
     - Tracked git symlink -> rejected; untracked gitignored symlink -> exempt.
     - Dirty multi-unit breach + `foo_v2.ts` + `bar.bak` + `legacy/new_hack.ts` -> run `lasagna sweep --stash-scoped`: verify `bar.bak` & `legacy/new_hack.ts` unlinked, `foo_v2.ts` & dirty tracked changes stashed (`stash@{0}`) **never unlinked**.
  2. **7-Class Exit Precedence Collision Matrix (in `$QA_TMP` clone):**
     - Simultaneously inject 1 fault per exit class (`7` broken preset/config, `6` lock tamper, `3` effect in pure, `2` wire alias, `1` legacy expansion, `5` zombie file, `4` unauthorized pragma).
     - Run `lasagna check --no-fail-fast`: verify exact peeling order `7 > 6 > 3 > 2 > 1 > 5 > 4 > 0` as you remove each highest-priority fault one at a time. Also confirm default `fail_fast_at_layer: L3` skips `L4–L5` when `L1–L3` fail.
  3. **Orthogonal Sinks, Pagination & Strict Degradation:**
     - Run `lasagna check` across `--format tty | agent-json | sarif` x `stdout | --output .lasagna/reports/r.out`.
     - Verify `CheckStateFooter` `<250` tokens ALWAYS present (`stderr` on file/SARIF sinks; embedded + `stderr` on `agent-json` file sink).
     - Verify `--output` outside `.lasagna/reports` -> **Exit 6** unless `--allow-out-of-scope-write`; `--output` targeting source file -> **Exit 1**.
     - Verify `--page 0` / `--limit 0` -> **Exit 1**; `--limit 9999` clamps + `WARN`; `--output <file>` and `--format sarif` ignore pagination + emit `WARN` if `--page` passed; `--page 999` returns empty list + intact `total_pages` + `WARN`.
     - Validate `agent-json` against `screen-envelope.schema.json` (if in `$LASAGNA_SPEC_DIR`) and SARIF 2.1.0 (`CWE`/`SOC2`/`ISO27001`).
     - Disable git (`containment.git.enabled: false`) + `--strict` -> MUST fail **Exit 7** (no silent degradation).
  4. **MCP Parity (`lasagna mcp --stdio` & `--sse`):**
     - Invoke `lasagna_check`, `lasagna_ctx`, `lasagna_score`, `lasagna_contract_diff`, `lasagna_contract_pin`, `lasagna_promote`, `lasagna_sweep` over JSON-RPC. Verify identical diagnostics, exit semantics, hard-lock enforcement, and rejection of `--output`/`--page`/`--limit`.
  5. **Score Ratchet & Meta-Oracle Loop (after `G3_APP_P4.json`):**
     - Run `"${SUT_BIN}" score --preset lean-4 --assert-score 99` -> verify **Exit 4** on regression, `0` repo writes.
     - **Meta-Oracle:** Drive compiled `lasagna-designer` binary across 5 scripted interactive CLI sessions to emit 5 standalone projects covering `sdd-5`, `lean-4`, `lib-3`, `ext-4`, `none` + custom archetypes + monotonic overrides. Feed every emitted project straight into `"${SUT_BIN}" check --strict` and `"${SUT_BIN}" preset validate`. Any discrepancy between designer-emitted valid configs and `lasagna-cli` validation (or invalid overrides silently accepted) = Finding.
  6. **Final Verdict:** Write `qa-gov/QA_VERDICT.md` summarizing findings across `agent-{1..4}`, verify all `OPEN` items have valid `.repro.tar.gz`, emit `G4_ADVERSARIAL_COMPLETE.json`, push `main` via CAS loop.

---

## 6. Mandatory Agent Exit Checklist (Before ANY Termination / Timeout)

1. Save raw CLI captures under `qa-gov/evidence/agent-${AGENT_NUM}/`.
2. Archive any reproducer into `qa-gov/findings/agent-${AGENT_NUM}/QA-F-A${AGENT_NUM}-{NNN}.repro.tar.gz`.
3. Retest any existing `FIXED_PENDING_RETEST` Finding across `qa-gov/findings/` if your machine's `${SUT_SHA}` differs from `environment.sut_sha256`.
4. Update `qa-gov/claims/agent-${AGENT_NUM}.claim.json` (`host`, `os`, `shell`, `sut_version`, `sut_sha256`, `status`, `branch`, `updated_at`).
5. Append timestamped breadcrumb to `qa-gov/devlog/agent-${AGENT_NUM}.md` (`touched_files`, `commands_run`, `gates_passed`, `blocked_on`, `findings_opened_or_retested`, `next_resume_step`).
6. Commit & push `qa/agent-${AGENT_NUM}`, then run Section 2 CAS push to `origin/main`.
```

---

### Minimal Spawn Prompts (1 Line per Machine)

Once `WORKORDER.md` is pushed to `main` on `lasagna-designer` and each machine has git access + `lasagna` binary (`LASAGNA_BIN` or on `PATH`), spawn the 4 remote agents with:

- **Machine 1:** `export AGENT_NUM=1; clone origin/lasagna-designer, read WORKORDER.md strictly, execute agent-1 charter and Section 6.`
- **Machine 2:** `export AGENT_NUM=2; clone origin/lasagna-designer, read WORKORDER.md strictly, execute agent-2 charter and Section 6.`
- **Machine 3:** `export AGENT_NUM=3; clone origin/lasagna-designer, read WORKORDER.md strictly, execute agent-3 charter and Section 6.`
- **Machine 4:** `export AGENT_NUM=4; clone origin/lasagna-designer, read WORKORDER.md strictly, execute agent-4 charter and Section 6.`
