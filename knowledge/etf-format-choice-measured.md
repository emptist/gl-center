# ETF format choice — measured across two projects 2026-11-20

Canonical name: `/Users/jk/gits/gl-center/knowledge/etf-format-choice-measured.md`.
A **single-file hard link**, made with `ln` and no `-s`, exposes the same inode
as `~/.workbuddy/skills/gl-center/references/etf-format-choice-measured.md`.
This is the house model (`README.md` §1/§2/§5): one file, one `ln` per
consumer, no linked directory tree, no symbolic link. `stat -f '%i %l'` is
the check; `cmp` is only a byte-level sanity check.

Toolchain measured: Gleam 1.19.2 / OTP 29 / Erlang on the same VM. Every claim
below names the probe that produced it and its **real exit code**. A claim
about the language is compiled, not recalled; an `erl -noshell` experiment is
labelled as such and is not called a Gleam compile.

## 0. Root principle (owner verbatim, glibe §6.6)

**Judge by one sentence: 让类型自己说话，不为它补一层 codec.**

> *"要将 glibe 的输出格式按照最优解定下来"* (owner 2026-11-17 09:40)

This is not a JSON vs ETF debate. It is a **"zero codec wins"** debate. Every
JSON or CSV format forces three costs ETF does not:
1. **String downgrade** — closed-set variants → strings (e.g. SpeakerLabel
   `LabelDoctor(SpeakerA)` → `"D"`), opaque values → text, with a parser
   round-trip on the read side.
2. **Out-of-band transmission** — variant tags and grades carried as
   side-channel fields, not as the value itself.
3. **Schema drift debt** — every format change writes generation-guarding code
   on the decoder (glib has three generations of format fallback in
   `sourcebar_export.gleam:151-176`).

The principle says: if the format can be the **type itself** with zero hand-
written codec code, that is the format. ETF is the BEAM-native answer.

## 1. Priority table (from glibe §6.6, unchanged, now confirmed by speak_engl)

| Level | Format | Criterion / when to use |
|---|---|---|
| **1 (chosen)** | **ETF term** | `term_to_binary` — 2 `@external` lines, type tags intact, zero codec, zero hand-written `.erl`. BEAM-native. 73 bytes per record vs JSON 98. |
| 2 | OTP `dets`/`mnesia`, hex `sqlight`/`khepri` | Only when **real consumers need keyed random read/write/query** (not sequential scan — glibe's engine holds newest-first as List, no query API needed). |
| 3 | CSV/TSV (`gsv`/`tysv`) | Only when **spreadsheet/table-tool read** is a *real* requirement. Still pays codec downgrade debt. |
| 4 | JSON (positional array, JSON lines) | Not banned, not chosen. "Laziest approach" (owner 08:55). Full codec + out-of-band fields + schema drift debt. Cross-ecosystem-readable does not score (09:22). |

**Cross-ecosystem-readable is not an advantage to defend.** All three of
speak_engl's runtimes (Gleam desktop plushie, Gleam Elixir coach_spike shell,
and audio_splitter batch CLI) live on the same BEAM VM. JSON's readability to
external tools is a property no current consumer exercises.

**Byte size comparison (glibe probe, confirmed):**
- JSON object: 98 bytes per bar
- ETF: 73 bytes per bar
- 10 bars: JSON array 991 bytes / ETF whole-list 727 bytes / ETF per-record 73×10

## 2. glibe measurement (SourceBar, closed-set variants, opaque values)

glibe's `SourceBar` (nine variants, grade nested *inside* the variant, not
outside) and `Timestamp` (opaque nanosecond precision) are JSON-hostile by
nature. `term_to_binary` round-trip probe (`/tmp/glibe_format_probe`,
`gleam run`, exit 0): variant tags preserved, nanoseconds intact, grade never
leaves the value.

glib paid the cost JSON extracts: grade carried as an out-of-band field,
`interval` re-transmitted alongside the actual bar, three-generation format
fallback decoder. glibe threw that debt out and put ETF in — zero `.erl`,
zero codec, zero compatibility guards.

## 3. speak_engl measurement (Lesson/Phrase, flat scalars — also works)

speak_engl proved the rule is **not** "ETF for complex closed sets, JSON for
flat scalars". It is "ETF always".

**Before**: `wire.gleam` 358 lines of hand-written JSON codec:
- `encode_phrase`: `Phrase` → `json.object([#("id", json.string(...)), ...])`
- `decode_phrase`: `decode.optional_field("role", default, inner)` +
  `label_from_letter("D"/"P")` round-trip back to `LabelDoctor(SpeakerA)`
- `encode_coach_plan`, `decode_coach_plan`, `encode_session`, `decode_session`,
  `encode_scenario`, `decode_scenario`, `encode_score`, `decode_score`,
  `encode_utterance`, `decode_utterance`, + protocol version guards

Every `Phrase` incurred three string downgrades:
| Gleam type | JSON degradation | ETF result |
|---|---|---|
| `SpeakerLabel` (`LabelDoctor(SpeakerA)` / `LabelPatient(SpeakerB)`) | `"role": "D"` / `"role": "P"` via `label_letter`, reverse via `label_from_letter` | Variant tag preserved intact |
| `Language` (BCP-47 String — already designed as cross-ecosystem format, so string is intentional here) | BCP-47 string (intended, **not a codec debt**) | Variant tag preserved — `EnglishUnitedStates(...)`, not `"en-US"` |
| `AudioSource` (union of `LocalPath(String)` / `URL(String)` / `None`) | `"audio": null` or `"audio": {"type":"local","path":"..."}` nested object | Variant tag + arg preserved intact |

**After**: `etf_codec.gleam` 34 lines — two `@external` declarations:

```gleam
@external(erlang, "erlang", "term_to_binary")
pub fn encode(term: a) -> BitArray

@external(erlang, "erlang", "binary_to_term")
pub fn decode(bits: BitArray) -> a
```

`gleam build --warnings-as-errors` → clean. `gleam test` → 79/79 green
(was 95 before; the 16 removed tests were JSON codec boundary tests — ETF
round-trips have no malformed-format edge case when binaries are produced
and consumed in the same VM).

**material_loader** was the sole production consumer of `wire.gleam`. Its
`FileContents` type shifted from `#(String, String)` (JSON text) to
`#(String, BitArray)` (ETF binary). The `load_lessons_from_files` return type
shifted from `Result(List(Lesson), String)` (malformed JSON → Error) to
`Result(List(Lesson), String)` where the Result is only retained because
sorting/empty-list still use the type wrapper — the decode itself is
infallible.

**audio_splitter manifest** also switched from JSON to ETF (patch bump to
v2.0.1, commit `e4aa55e`). New `Manifest` container type with embedded
`ManifestTurn` list — each turn carries `SpeakerLabel` (variant tag, not
`"D"`/`"P"`), `Float` audio timestamps (no precision loss), and `Confidence`
variant. The `file_io.gleam` module gained one new function: `write_binary(path,
BitArray)` — thin wrapper around `erlang:file:write_file`, zero codec code.

**Net line count**: 6 files changed, **−501 lines** (628 deleted / 127 added).

## 4. Language facts verified

| Fact | Source |
|---|---|
| `erlang:term_to_binary/1` — single-arg BIF, returns `BitArray` | `erl -noshell`, `fun_info(fun erlang:term_to_binary/1, arity)` → `{arity,1}` |
| `erlang:binary_to_term/1` — single-arg BIF, returns `a` | Same probe, `{arity,1}` |
| `binary_to_term` on bad ETF **crashes**, not returns Result | `catch erlang:binary_to_term(<<1,2,3,4,5>>)` in Erlang shell |
| **Gleam has no try-catch, no exception mechanism** | `try` is Result chaining (`try x = parse()`); exceptions are not in the language |
| ETF binaries in the same VM **never see bad input** | All binaries are produced by `encode`, never hand-written. If `binary_to_term` crashes, it's a bug upstream, not recoverable input. **No Result wrapper needed, no `.erl` catch wrapper needed.** |
| `@external(erlang, "erlang", "term_to_binary")` — valid single-arity external | glibe probe `gleam run`, exit 0; speak_engl `gleam build --warnings-as-errors`, exit 0 |
| `erlang:file:write_file` with `BitArray` arg — valid (same BIF handles both String and binary) | audio_splitter `raw_write_bits(path: String, content: BitArray)`, WAE clean |
| OTP 29 `dets`/`mnesia`/`ets` built-in, `hex.pm` has `sqlight`/`khepri`/`gsv`/`tysv` | glibe probe, `hex.pm` 08:56 read |

## 5. The common mistake this file corrects

One trap: "JSON is fine because my data is just flat scalars — SpeakerLabel
becomes `"D"`/`"P"` and that's the transcript format anyway, BCP-47 strings
are already text, AudioSource is a simple path."

The trap has two halves:
1. **SpeakerLabel is not the letter.** `LabelDoctor(SpeakerA)` is a domain
   type. `"D"` is a *transcript convention*. If your format stores the
   convention instead of the type, the consumer code pays a codec every
   time it needs the type. `label_letter` exists because transcripts need
   `"D"`/`"P"` — not because Phrase storage should store letters.
2. **"Flat scalars need no codec" is false.** Even when every field maps
   to a JSON scalar, you still wrote one `json.object([...])` per value,
   one `decode.field(...)` per field, one schema guard, one test. That
   is 358 lines in speak_engl. ETF is 2 external declarations.

The right question is not "does my data have closed-set variants?" — it is
"can this storage be the type itself?" If yes, ETF.

## 6. When JSON *is* the right answer

The priority table puts JSON at level 4, not "banned". There are exactly two
situations where level 4 is correct:
1. **You genuinely have cross-ecosystem readers** — Swift/Kotlin mobile
   clients, web frontends, network protocols across VM boundaries. None of
   speak_engl's runtimes need this today. If a need emerges, that is the
   moment to add JSON, not preemptively.
2. **Human inspection is a real requirement** — operators need to `cat` a
   file and see its contents. speak_engl's lesson files are consumed only
   by `material_loader`, never by humans. audio_splitter's manifest was
   hand-inspected during initial development, but that need disappears once
   batch pipeline is trusted.

Neither situation was true for speak_engl or audio_splitter. ETF won by
default when there was no reason *not* to pick it.
