# Gleam BEAM Interop — speak_engl Project Case Study

**Why this matters:** speak_engl is a real product using Gleam on the BEAM
with **both** a pure-Gleam desktop target (plushie) **and** a Gleam + Elixir
mobile target (Mob). The mobile side uses exactly one Elixir file as glue
to host Gleam domain logic. This case study documents the decisions that
kept the boundary clean and the bugs that crossed it.

Companion reference: `gleam-beam-interop.md` (generic rules and cheat sheet).

---

## 1. Two Platforms, One Domain

speak_engl trains English speakers with audio-based medical dialogues.
Both platforms share the **same Gleam domain core** via path dependency:

```toml
# Both platforms/desktop/gleam.toml and platforms/coach_spike/gleam.toml
[dependencies]
speak_engl = { path = "../.." }
```

| Layer | Desktop (plushie) | Mobile (Mob) |
|-------|-------------------|--------------|
| Domain core | **Gleam only** — `src/speak_engl/*` | **Same shared Gleam** |
| Platform voice | Gleam `voice.gleam` — `say` (TTS) + whisper_cpp (STT) | Mob.Speech (iOS/Android) + MobSpeech (STT) |
| UI framework | plushie_gleam (pure Gleam) | Mob (Elixir framework, has macros) |
| Glue layer | **None** — same language everywhere | **Exactly one Elixir file** |

---

## 2. The One Elixir File — What It Actually Does

File: `platforms/coach_spike/lib/speak_engl/coach_screen_live.ex` (~460 lines)

| Responsibility | Why Elixir | Gleam alternative? |
|---------------|-----------|-------------------|
| `use Mob.Screen` macro host | Gleam cannot invoke Elixir macros | ❌ Impossible |
| `Mob.Audio.play`, `Mob.Speech.speak`, `MobSpeech.listen` | Mob platform APIs are Elixir | ❌ Impossible |
| `handle_info({:speech, :done}, ...)` | GenServer mailbox callbacks must be Elixir | ❌ Impossible |
| `handle_info({:audio, :playback_finished}, ...)` | Same as above | ❌ Impossible |
| `Process.send_after` / `Process.cancel_timer` | TTS timeout guard, STT auto-over timer | ❌ Impossible |
| `resolve_audio_path(path)` | Uses Elixir `Application.app_dir()` | ❌ Runtime-specific |
| `translate_side_effects(commands, socket)` | Enum.reduce over Mob socket, platform deps | ❌ Mob sockets only exist in Elixir |
| Call Gleam domain (was `translate_status`, now delegate to Gleam) | Elixir → Gleam BEAM call | ✅ We pushed this to Gleam! |

### Key decision: pure logic belongs in Gleam

**Before:** Elixir `translate_status/2` — `cond do :start_tts in commands -> "speaking", :round_ready in commands -> "ready", true -> fallback end`.
This is a `cond` with a silent `true -> fallback` — if a new `UiCommand` variant
got added (say, `SttListening`), this function would silently fall through
instead of updating. A bug waiting to happen.

**After:** Gleam `coach_ui.status_from_commands/2` — `case commands { [StartTts, ..] -> "speaking", ..., [SttListening, ..] -> "recording", ..., [] -> fallback }`.
Gleam's **exhaustive pattern matching** is enforced by the compiler. When
`ui_command.gleam` adds a new variant, this function fails to compile until
it handles the new case.

The Elixir shell now calls it directly:
```elixir
# In handle_mount / handle_speak / handle_submit ...
status = :speak_engl@coach_ui.status_from_commands(commands, socket.assigns.status)
Mob.Socket.assign(socket, :status, status)
```

---

## 3. Cross-Language Bug Patterns Caught

### 3.1 Elixir `:StartTts` never matches Gleam `StartTts`

**Bug:** Developer wrote `:StartTts in commands` (PascalCase) in Elixir
pattern match. It would never match a value produced by Gleam `StartTts`
because Gleam compiles variant names to snake_case atoms.

**Root cause:** Elixir convention is PascalCase atoms (`:MyModule`), so
the developer assumed Gleam follows the same convention. It doesn't —
Gleam compiles its own PascalCase variants to snake_case on BEAM.

**Fix:** Always `:start_tts`, `:round_ready`, `:show_feedback` — snake_case.

### 3.2 Elixir `cond` silently drops new variants (the real one we hit)

**Bug:** `ui_command.gleam` added `SttListening` and `SttProcessing` variants
for voice input state. Elixir's `cond` with `true -> fallback` silently
missed them and returned the previous UI state — "recording" instead of
"scoring". No compile warning, no runtime crash.

**Fix:** Pushed `translate_status` to Gleam as exhaustive `case`. Now adding
any new UiCommand variant forces a Gleam compile error until the handler
is updated.

### 3.3 Mobile's Gleam deps got out of sync

**Bug:** We added `audio_splitter` to desktop's `gleam.toml` but forgot
mobile's. Mobile's `gleam build` failed with "Unknown module
`audio_splitter/dialogue_types`" even though the shared domain `content.gleam`
imports `SpeakerLabel`, `LabelDoctor`, etc.

**Root cause:** Both platforms path-depend the same domain, but each declares
its own transitive deps in `gleam.toml`. Adding to one and not the other is
easy.

**Fix:** Keep both `gleam.toml` dep lists in sync. When adding a dep to
one, immediately add it to the other.

### 3.4 probe_mic blocks plushie testing forever

**Bug:** Desktop Init calls `voice.probe_mic()` which runs
`ffmpeg -f avfoundation -i :0`. Under the plushie testing sandbox, ffmpeg
could hang waiting for microphone access. plushie's default 10-second
session timeout detonates.

**Fix:** Shell-level guard — fork ffmpeg to background, kill after 1s:
```bash
ffmpeg ... & PID=$!
(sleep 1 && kill $PID 2>/dev/null) &
wait $PID
echo DONE
```
Plus `PLUSHIE_TEST_TIMEOUT=30000` when running desktop tests.

### 3.5 Desktop/Mobile platform sync drift

**Bug:** Domain emits `[PlayAudio(LocalPath(...)), StartTts]` — "play the
native mp3 clip, then speak the teacher phrase." Desktop handled both.
Mobile's Elixir had no `{:play_audio, ...}` match clause — it fell through
to `_cmd`, meaning mobile users **never heard the pre-recorded mp3 clip**,
only the TTS teacher voice.

**Fix:** Added `{:play_audio, {:local_path, path}}` → `Mob.Audio.play(...)`
in `translate_side_effects`, plus `handle_info({:audio, :playback_finished}, ...)`
callback, plus Gleam `coach_screen.handle_audio_done/1` →
`coach_controller.audio_done/1`.

---

## 4. Commands Cheat Sheet (verified)

```bash
# Build + type-check (slow, final step)
gleam build --warnings-as-errors

# Test (platform-specific)
cd platforms/desktop   && PLUSHIE_TEST_TIMEOUT=30000 gleam test
cd platforms/coach_spike && gleam test

# Format (never skip --check)
gleam format --check   # dry-run
gleam format           # apply

# LSP restart after activationEvents patch
ps aux | grep "gleam lsp" | grep -v grep | awk '{print $2}' | xargs kill

# Inspect Gleam variant repr via Erlang direct call
cd platforms/desktop
erl -pa build/dev/erlang/speak_engl/ebin \
    -pa build/dev/erlang/gleam_stdlib/ebin \
    -pa build/dev/erlang/gleam_erlang/ebin \
    -pa build/dev/erlang/edit_distance/ebin \
    -noshell -eval '
      Status = speak_engl_coach_ui:status_from_commands(
        [speak_engl_ui_command:start_tts()], "fb"),
      io:format("~p~n", [Status]). halt().'
```

---

## 5. Hard-Earned Principles

| # | Principle | Why |
|---|-----------|-----|
| 1 | **Elixir only for what Gleam CANNOT do** | Gleam exhaustive case beats Elixir cond every time |
| 2 | **Pure logic → Gleam. Shell → platform glue** | Enables exhaustive case compile checks |
| 3 | **Every UiCommand variant change: check all shells** | Domain change = shell change across all platforms |
| 4 | **Keep `gleam.toml` deps in sync across platforms** | Path-dep shared domain needs same transitive deps everywhere |
| 5 | **Shell guards for real IO in test Init** | Testing sandboxes deny hardware access; don't let IO hang the runner |
| 6 | **Gleam variant → BEAM: always snake_case** | PascalCase atoms never match; `:start_tts`, not `:StartTts` |
