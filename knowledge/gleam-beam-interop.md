# Gleam ↔ Elixir ↔ Erlang on the BEAM — Interop Reference

Authoritative reference for mixing Gleam, Elixir, and Erlang on the BEAM VM.
Based on gleam.run/documentation/externals/ plus hard-won project experience.

Last revised: 2026-11-21

---

## 1. Language Boundary — When to Use What

### 1.1 Elixir: only for what Gleam CANNOT do

Gleam compiles to Erlang `.beam` — it can call any BEAM function directly.
Use Elixir ONLY where Gleam hits a hard ceiling:

| Gleam can't | Elixir role |
|-------------|-------------|
| Invoke Elixir macros (`use X`, `deflive`, etc.) | Macro host shim |
| GenServer mailboxes / `handle_info/2` callbacks | Event callbacks |
| `Process.send_after` / `Process.cancel_timer` | Timers and timeouts |
| Any Elixir-specific runtime module (`Mob.*`, `Ecto.*`, etc.) | Platform API bridge |
| Elixir `apply` with dynamic module atoms | Dynamic dispatch |

### 1.2 Gleam CAN do — don't write Elixir for these

Pure functions, data transformation, pattern matching — **always Gleam**.

❌ BAD: Elixir `translate_status/2` with `cond do true -> fallback end`.
     Silently swallows unknown variants when someone adds a new UiCommand.
✅ GOOD: Gleam `status_from_commands/2` with exhaustive case.
     Compiler forces update every time a new variant is added.

### 1.3 Desktop vs Mobile — Platform Layer Anatomy

| Platform | Gleam-only | Elixir |
|----------|-----------|--------|
| Desktop (plushie) | ✅ Everything — plushie_gleam is Gleam | ❌ None |
| Mobile (Mob/Elixir) | Domain + adapter (`coach_screen.gleam`) | Mob.Screen host + platform API shim |

---

## 2. BEAM Interop Cheat Sheet

### 2.1 Gleam → Elixir/Erlang (requires `@external`)

```gleam
/// Erlang :os.cmd — shell command
@external(erlang, :os, "cmd")
pub fn os_cmd(command: Charlist) -> BitString

/// Erlang io:format — debug print
@external(erlang, :io, "format")
pub fn format(format: String, args: List(Dynamic)) -> Nil

/// JavaScript target (if you ever build for JS)
@external(javascript, "./platform.mjs", "runCmd")
pub fn run_js(path: String) -> Nil
```

Rules:
- `@external(erlang, ModuleAtom, "function_string")` — **module atom, function as string**
- NEVER call Erlang directly from Gleam without `@external` — compiler rejects it
- This is Gleam's compile-time guard against unmanaged side effects

### 2.2 Elixir → Gleam (zero setup — pure BEAM)

Gleam compiles every module to a standard Erlang module. Elixir calls it
like any other Erlang code. Only trick: **Gleam module name encoding**:

| Gleam path | BEAM module atom |
|-----------|-----------------|
| `coach_ui` | `speak_engl@coach_ui` |
| `voice` | `desktop@voice` |
| `ui_command` | `speak_engl@ui_command` |
| `gleam/io` | `gleam@io` |

**Rule:** `/` → `@`, plus the top-level Gleam package name as prefix.

**Call syntax:**
```erlang
%% Erlang
Status = speak_engl_coach_ui:status_from_commands(Cmds, "fallback").
```
```elixir
# Elixir
status = :speak_engl@coach_ui.status_from_commands(commands, "fallback")
```

This is a **first-class documented feature**, not a hack. Zero runtime
overhead — same BEAM VM, same `.beam` format.

### 2.3 Custom Type Variant → BEAM Representation

Gleam externals docs (gleam.run/documentation/externals/) specify:
- **PascalCase** Gleam variant names → **snake_case** atoms in BEAM
- **0-field variants** → plain atoms
- **1+ field variants** → tagged tuples

| Gleam | Erlang/Elixir |
|-------|---------------|
| `StartTts` | `:start_tts` |
| `StopStt` | `:stop_stt` |
| `RoundReady` | `:round_ready` |
| `PlayAudio(LocalPath("foo.mp3"))` | `{:play_audio, {:local_path, "foo.mp3"}}` |

⚠️ **CRITICAL GOTCHA:** Never write `:StartTts` (PascalCase atom) in Elixir
pattern match — it will **NEVER** match a Gleam-emitted value. Always use
`snake_case` atoms.

### 2.4 Gleam Type → BEAM Representation

| Gleam | BEAM repr | Elixir |
|-------|-----------|--------|
| `String` (utf-8 binary) | binary `"hello"` | `"hello"` — same |
| `Charlist` | charlist `'hello'` | `'hello'` — same |
| `Int`, `Float`, `Bool` | native BEAM | Same |
| `Option(T)` | `:none` or `{:some, value}` | `:none`, `{:some, v}` |
| `Result(O, E)` | `{:ok, value}` or `{:error, value}` | `{:ok, v}`, `{:error, v}` |
| `List(T)` | `[h | t]` (proper list) | Same |
| `Tuple(A, B)` | `{a, b}` | Same |
| `#(T1, T2, T3)` | `{t1, t2, t3}` | Same |
| Record `Person(name, age)` | `{person, name, age}` | `{person, "Alice", 30}` |

---

## 3. Cross-Language Bug Patterns (verified, never repeat)

| Bug | Root Cause | Fix |
|-----|-----------|-----|
| Elixir `:StartTts` never matches Gleam `StartTts` | Wrong atom case | `:start_tts` (snake_case) |
| Elixir `cond do true -> fallback end` silently drops new Gleam variants | Elixir pattern matching isn't exhaustive | Push the mapping to Gleam as exhaustive `case` — compiler enforces |
| Calling Gleam from Erlang/Elixir with wrong module name | Forgetting package prefix | `path/to/mod` → `pkg@path_to_mod` |
| Calling Erlang from Gleam without `@external` | Gleam compile-time guard | Add `@external(erlang, :mod, "func")` |

---

## 4. Further Reading

- Official: https://gleam.run/documentation/externals/
- Official: https://gleam.run/documentation/advanced-interop.html
- Project-specific: `.trae/rules/gleam-beam-interop.md` (in speak_engl)
- **跨语言 FFI（Rust ↔ BEAM via NIF / Port）**：`knowledge/rust-beam-nif-interop.md` — 本文档只覆盖 BEAM 内部三种语言互通；遇到 Rust 系统库（tray-icon / AppKit / 加密）需要 NIF 或 Port 时看那边
