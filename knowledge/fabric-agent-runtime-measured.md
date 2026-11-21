# fabric 0.5.0 — measured: can a Gleam project use it? (2026-11-21)

Canonical name: `/Users/jk/gits/gl-center/knowledge/fabric-agent-runtime-measured.md`.
Single-file hard-link discipline (README §1/§2/§5), no symlink, edit in place only.

**Question investigated** (owner, 2026-11-21): *"take a look at this to see if we can use
it: https://hex.pm/packages/fabric/0.5.0/files"*.

## 0. What it is — from first-party sources, not a summary

- `[Hex API]` `https://hex.pm/api/packages/fabric` + `/releases/0.5.0`: name `fabric`,
  latest stable **0.5.0**, inserted **2026-10-27**, 0.5.0 released **2026-11-20**
  (yesterday). License **Apache-2.0**, publisher/owner **lostbean**. Downloads 35
  (day) / 876 (week) / 1489 (all). No retired versions, no security advisories.
- `[官方文档]` hexdocs `https://fabric.hexdocs.pm/` verbatim: *"A bounded, typed LLM
  agent runtime for Gleam ... typed tools, an explicit policy gate, a pure controller,
  and a thin OTP runner with cancellation."* *"Fabric targets Erlang and requires
  Gleam 1.18 or later."*
- **It is an LLM agent runtime, NOT a GUI / chart / data library.** Nothing to do with
  plushie. Its domain: bounded LLM agents + durable control graphs with typed tool
  boundaries, policy-gated effects, approval/recovery, supervised run store.

## 1. Can it be installed and compiled here? — YES `[实证]`

Measured on this machine, Gleam **1.19.2**, OTP 29, isolated throwaway project at
`/tmp/fabric_probe/probe` (2026-11-21):

```
gleam new probe                 # note: this Gleam's `new` has NO --target flag
gleam add fabric                # resolved 21 packages, 11.69s, exit 0
gleam build --target erlang --warnings-as-errors   # 49.22s, exit 0, no warnings
gleam docs build                # exit 0
```

Resolved versions (all co-exist with try_plushie's ranges): `fabric 0.5.0`,
`gleam_stdlib 1.1.0`, `gleam_otp 1.3.0`, `gleam_json 3.1.0`, `gleam_erlang 1.3.0`,
`gleam_time 1.11.0`, `gleam_crypto 1.6.0`, `json_blueprint 2.2.0`, `llm_wire 0.2.0`,
`http_gun 0.2.0`, `sinal 0.1.0`, plus `gun`, `telemetry`, `youid`, etc.

**Compatibility with the lab project**: try_plushie's `gleam.toml` already pins
`gleam_stdlib >=1.0 <2`, `gleam_json >=3.1 <4`, `gleam_time >=1.11 <2`,
`gleam_erlang >=1.3 <2` — every shared dependency resolves inside those ranges.
So adding fabric would NOT force a dependency downgrade. (Not done — see §4.)

## 2. Does a real agent run? — YES `[实证]`

Wrote a smoke test using the in-memory store and a **pure model function** (no network,
no LLM provider): `model.new(fn(_) -> Ok(FinalAnswer("42", None)))`, an agent with
`agent.with_answer(codec.int())`, `store.in_memory` → `fabric.start` → `fabric.await`.

```
gleam test --target erlang   ->  1 passed, no failures
```

So the core loop (build checked agent → supervised run → typed answer → stop store)
**actually executes on this machine**. Two integration gotchas found:
1. `json_blueprint` and `gleam_time` must be **direct** deps if your code imports
   `codec` / `duration` — otherwise Gleam 1.19 emits "transitive dependency imported"
   warnings (fabric re-exports none of them).
2. gleeunit in this toolchain: `should.fail()` takes **no arguments**.

## 3. Capabilities / limits — verbatim from official docs `[官方文档]`

Provides: checked agents with typed tools + typed final answers + explicit limits;
bounded model attempts / concurrent tool bodies / timeouts / optional budgets;
policy gate with approval, rejection, cancellation, effect reconciliation; supervised
store with run records, reopen/recover after process loss; typed conditional graphs
with durable routes, signals, jobs, forks; model callback or `llm_wire` adapter.

Does **NOT** provide (verbatim): *"retrieval or vector storage, agent token streaming,
remote agent protocols, distributed Erlang, or general workflow compensation."*
Directory store survives process/VM restart on one host but **not power loss**; use an
application backend (optional PostgreSQL adapter) for production durability.
**PostgreSQL adapter release still requires fabric `>=0.4 <0.5`** — so using it pins
you to 0.4, no 0.5 adapter yet (stated in official README).

Design stance worth noting: a `Model` is a **pure function** `Request -> Reply`; Fabric
keeps the transcript and sends it whole each turn. Execution bounds must be set
explicitly — model/tool timeouts are not a whole-run deadline.

## 4. Verdict — "can we use it?" depends on the job

| Intended use | Verdict |
|---|---|
| Add to try_plushie for the chart / realtime feed / GUI | **No** — different domain; chart/analysis part is a test subject, not the goal (owner 2026-11-21) |
| Depend on it from any Gleam/BEAM project *today* | **Technically yes** — installs, strict-builds, and runs a real in-memory agent here |
| Back the workbuddy self-improvement / Memory-extraction main line | **Plausible but NOT established** — see below |

**Main-line relevance, honestly graded `[推断]`**: the owner's current main line is
workbuddy's `self-improving-agent` — capture learnings/errors/corrections into durable
cross-session memory. Fabric's approval-gated effects, durable run records, and
recovery-after-process-loss are *structurally similar* concerns. But:
- Fabric runs **LLM agents with typed tool calls**; the self-improvement job is
  **persisting memory into workbuddy's memory files**, which is not an LLM-agent
  orchestration problem today.
- Fabric does no retrieval/vector storage and no token streaming — it is a runtime,
  not a memory store. It would add 21 deps to a job currently done by file writes.
- **No evidence** the owner intends to re-architect self-improvement around fabric.
  Do not promote this to a decision. If pursued, the next step is a spike that
  actually expresses one learn/error/correction as a typed fabric tool + policy.

## 5. Reproduce

```
cd /tmp && gleam new probe && cd probe && gleam add fabric
gleam build --target erlang --warnings-as-errors && gleam docs build
# write the in-memory model smoke test (§2), then:
gleam test --target erlang
```

## 6. Can it act as a coding-agent engine for Gleam programming? (owner clarify 2026-11-21)

**Owner re-framed the question**: not "use it inside try_plushie", but "in the coding
environment, can it help with Gleam programming" — i.e. is Fabric usable as the
engine of a coding agent (read/write files, grep, run `gleam build`, call an LLM)?

**First-party source audit** (`gleam add fabric` 0.5.0, read `build/packages/fabric/src/`):
- `fabric/tool.gleam` public API is a **tool-definition DSL only**: `define`, `bind`,
  `bind_settling`, `settle`, `with_replay`, `with_timeout`, `input`, `valid_name`.
  It defines what a tool *is*; it ships **no concrete tools**.
- The whole source tree has **no** file / shell / grep / edit / patch tool module
  (only `internal/executor.gleam`, an internal runner executor, not a command tool).
  Literal `write_file` / `read_file`: **zero occurrences** in all of `fabric/src`.
- `fabric/llm.gleam` exposes `model` / `configured_model` — real provider access goes
  through the `llm_wire` adapter + an **application-started HTTP Gun client**. `Model`
  is a pure `Request -> Reply` function; Fabric keeps the transcript and resends it
  whole each turn (no token streaming; official docs state this explicitly).

**Verdict**: usable as a **bare runtime skeleton** for a self-built coding agent
(agent loop + typed tools + policy gate + cancellation + durable recovery), but
**NOT an out-of-the-box coding assistant**. To make it write Gleam code you must
build everything a coding agent needs yourself, each as a `tool.define` with its own
json_blueprint codec: read file, write/edit file, grep, run `gleam build`/`gleam test`,
plus wire a real LLM provider and define the approval policy. Relative to an existing
coding agent (e.g. WorkBuddy), Fabric's incremental value is typed tool boundaries +
policy gate + recovery-after-process-loss; the cost is building all tools and the
provider hookup yourself. Graded `[推断]`: the "suits a coding-agent engine" framing
is structural reasoning — no evidence the owner decided to build one. No decision.

## 7. Hands-on spikes — what Fabric can/cannot do, measured (2026-11-21)

Owner: "新建一个测试项目尽情测试：在项目自身，以及在编程过程中，可不可以用、如何用、能帮你做什么".
Created `~/gits/hub/test_fabric` (gleam new), `gleam add fabric` 0.5.0, wrote 3 real spikes.
Key technique: a **scripted Model** (pure fn `Request -> Reply`, no network/LLM) drives the tool
loop deterministically — this exercises Fabric's real machinery without needing an API key.
Model decides turn-by-turn by inspecting `Request.messages` (`ToolResultMessage` content is
**JSON-encoded** — `codec.string()` yields a quoted string, so match with substring not equality).

### 7.1 Spike A — Fabric as a project runtime: YES `[实证]`
Typed tool `add(a,b)->Int` (json_blueprint codec), `policy.always_allow`, in-memory store,
scripted model: turn1 `ToolRequest` calling add, turn2 `FinalAnswer`. Result:
`SPIKE_A snapshot: turns_used=2 actions=1 status=Completed(done)` — the typed handler really
ran (snapshot actions recorded it), result round-tripped back into the transcript, typed final
answer produced. The full agent loop executes on this machine, no LLM/provider needed.

### 7.2 Spike B — can it be my coding assistant? YES, but I build everything `[实证]`
Real file tools `read_file`/`write_file` via `simplifile` touching real disk. Scripted model:
read a deliberately broken `pub fn main() { 1 + }` → write the fixed `1 + 2`. Result:
`SPIKE_B file_written=pub fn main() { 1 + 2 } turns=3 actions=2` — Fabric really changed a
file on disk. **But every piece of "intelligence" was mine**: I wrote the tools, their codecs,
and the scripted decision sequence. Fabric supplied the loop, the typed boundaries, the store,
the action record; it supplied **no** understanding of what "fix" means. Swap the scripted model
for `fabric/llm.model` + an llm_wire provider to get real cognition — that part is the app's job.

### 7.3 Spike C — policy gate protects against a dangerous tool: YES `[实证]`
Policy denies any action named `write_file`. Scripted model tries to write `/tmp/spike_c_...`.
Result: `SPIKE_C status_finished=true actions=1 file_exists=false` — the tool handler never ran;
the denial happened **before** execution and is auditable in the snapshot. This is Fabric's
real edge over a plain loop: typed policy gate + per-action record, useful if a coding agent
must be constrained (e.g. "no writes outside src/", "approve before delete").

### 7.4 What this means for "help me program"
- **能 (can)**: as a *runtime* for a self-built coding agent — loop, typed tool I/O, policy gate
  with approval/deny, per-action audit, recoverable store. All three verified by running code.
- **如何 (how)**: define each capability as a `tool.define` + `tool.bind` with a codec; write a
  `Model` (or wire `llm.model` to a provider); set a `Policy`; run via `store.in_memory` →
  `fabric.start` → `fabric.await` → `fabric.snapshot`. To actually *think*, a real LLM provider
  is required — the scripted model only proves plumbing.
- **帮我做什么 (what it does for me)**: today, nothing I (an already-capable agent) can't do
  directly — it would *wrap* tool calls in boundaries/approval/audit, at the cost of 19 deps and
  building every tool by hand. Its value appears when a coding agent must be **constrained and
  auditable** (policy gate + recovery), not for raw code-writing ability. Graded `[实证]` for the
  mechanisms; `[推断]` that this is worth adopting — no owner decision.
- **集成摩擦 `[实证]`**: importing `json_blueprint`/`simplifile`/`gleam_time` directly triggers
  "transitive dependency imported" future-warnings; fixing needs them as direct deps, but
  `gleam add` re-resolves against `repo.hex.pm` which timed out here (network, not Fabric).
  Plain `gleam build` / `gleam test` are clean (4 tests passed); only `--warnings-as-errors`
  rejects those 3 future-warnings. Tool results are JSON text — match by substring/parse, not
  raw equality.
