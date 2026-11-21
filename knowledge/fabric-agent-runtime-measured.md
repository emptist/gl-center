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
