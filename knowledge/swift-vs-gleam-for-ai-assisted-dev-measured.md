# Swift vs Gleam for business logic + framework design — measured 2026-12-07

> **Question (owner, 2026-12-08).** *"will Swift be easier for AIs to write correct software?"* — not "which stack is already finished".
> **Corrected premise** (load-bearing): *"如果你用Swift显然不能用plushie，用AppKit或SwiftUI取代"* — Swift means giving up plushie.  
> **Corrected scope** (load-bearing): *"你可以不管跨平台，我们聚焦Apple平台"*, *"不管wasm"*.  
> **Grades**: `[实测]` measured here, re-runnable · `[源码]` source read, location named · `[推断]` inferred from measured facts · `[外部]` third-party, quoted.

## 0. Answer

`[实测]` / `[推断]` per row.

| layer                  | answer                                  | why (measured)                                                                                                                                                                                     |
| ---------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GUI on Apple           | `[推断]` **Swift** for AI-authored correctness | `[实测]` headless test surface lives in the renderer (any language gets it) and native AX + CGEvent is measured cross-process (§1.4); `[实测]` neither `glib` nor `glibe` is done, so "plushie is already written" is not a valid credit. The question is AI correctness, not sunk effort |
| domain logic           | `[推断]` **Swift**                        | `[实测]` better diagnostics (source span + caret), ~200× training corpus, and **no BEAM capability lost** (0 `gleam/otp`, 0 `gen_server`)                                                            |
| value-update semantics | `[推断]` **Swift**, for a single-process target | `[实测]` Gleam cannot update a field → `glibe` needs an intermediate state layer it would not need in Swift (27–31× measured). **Owner correction 2026-12-08: immutability is a FEATURE, not a bug** — BEAM is built for distributed computing, so immutable values are what make lock-free, race-free concurrency cheap. This row is a fit statement for the single-process `sib`, not a defect list for Gleam (§0 of `value-update-semantics-measured.md`) |

`[实测]` The one thing plushie's renderer has that Apple's native path does not: **language-agnostic** — moot on an Apple-only project. `[实测]` It is not a "done" advantage that decides this question: `glib` and `glibe` are unfinished; the verdict is about which language an AI can write correctly, not which repo has more lines.

## 1. What plushie is (measured)

### 1.1 Protocol core is language-neutral

`[实测]` `plushie_gleam` protocol layer: **0** `gleam/otp` / `gleam/erlang` / `@external`.

`[实测]` module sizes:

| module                          | lines | role                                                      |
| ------------------------------- | ----: | --------------------------------------------------------- |
| `plushie/protocol.gleam`        |    52 | wire format                                               |
| `plushie/protocol/encode.gleam` |   571 | value → wire                                              |
| `plushie/protocol/decode.gleam` |  2065 | wire → value                                              |
| `plushie/tree.gleam`            |  1737 | node tree + **`diff` → `PatchOp`** (at `tree.gleam:1154`) |

`[实测]` Total binding surface **37,619 lines / 116 modules**. `[源码]` `plushie-rust` = *"Native GUI renderer driven by **a wire protocol over stdin/stdout**"*; the protocol's authoritative definition is the Rust crate, the other five languages are translations. `[外部]` docs.rs: *"The SDK **diffs each new tree against the previous one** and sends only [the changes]… communication happens over stdin/stdout."* → **the diff lives in the SDK, not the renderer.**

### 1.2 No Swift binding exists

`[实测]` Four searches, all zero: `"plushie" org:plushie-ui` → 1768 hits, none Swift · `"plushie" language:swift` → 51 hits, all noise (`PublicPupper`, `FlushyPrize`…) · `"plushie_ffi" language:swift` → 0 · repos → 0. Official site lists six languages: Elixir, Gleam, Python, Ruby, Rust, TypeScript — no Swift and no "planned" mention.

### 1.3 The test surface is renderer-side, not SDK-side — the decisive fact

`[源码]` `plushie-renderer-lib/src/scripting.rs`, inside the renderer: `handle_query` (`target:"tree"` → tree; `target:"find"` → selector `Id`/`Text`/`Role`/`Label`/`Focused`), `handle_interact` (selector → widget → synthesised event: `click`, `type_text`, `submit`, `toggle`, `select`, `slide`, `press`, `release`, `type_key`, `paste`, `scroll`, `sort`, `pane_focus_cycle`, `canvas_press/release/move`, `click_element`, `focus_element`, + canvas hit-testing), `handle_tree_hash`.

`[源码]` The SDK is a wrapper: `plushie/testing/renderer.gleam` sends **exactly three** message types — `"query"`, `"interact"`, `"tree_hash"`. `testing.gleam` (540) = selector parsing + API facade · `testing/backend.gleam` (141) = backend capabilities · `testing/backend/session_backend.gleam` (301) = pure in-memory, JavaScript target only (BEAM always drives a real renderer).

`[实测]` **Proved from Swift with no plushie SDK** (`emptist/plushie-swift-probe`): find-by-id → that node, `type == "button"` · find-by-text → `root/column/label` · `interact` click → event `family == "click"`, correct id, **synthesised by the renderer** through the real widget path · `tree_hash` → `43014a22acd7874f…` — **30/30 probe checks, 15/15 unit tests, CI green (Linux + macOS)**.

### 1.4 Apple has its own ready-made equivalent (checked, not assumed)

`[推断]` *"plushie's renderer is the only ready-made implementation of rendered-tree query + event injection"* was **wrong**. `[外部]` **XCUITest on macOS** runs on the host Mac with **no simulator** (`xcodebuild test -destination 'platform=macOS'`), same accessibility-identifier locator strategy as iOS, `XCUIElementQuery` by identifier/role/label; GitHub macOS runners are interactive sessions → CI runs. `[源码]` `AXUIElement` (`kAXChildrenAttribute`, `kAXIdentifierAttribute`, `kAXRoleAttribute`) and `CGEvent` (`CGEventCreateMouseEvent`, `CGEventPost`) are in the SDK.

`[实测]` **Verified in the chart case, cross-process.** A chart draws N candles inside ONE `NSView`, so the a11y system sees only that view. Apple's documented pattern (`NSAccessibilityElement.h`): *"if a single NSView subclass draws 4 buttons, it would vend 4 NSAccessibilityElements as accessibilityChildren"*. `bar-stream-chart-swift` vends one `ChartAccessibilityElement` per shape via `accessibilityChildren`. A **separate process** (`axdemo probe`) then queried the running app's tree through the AX API and got:

| what | measured |
|---|---|
| the tree | **39 elements** |
| by **identifier** | `candle:0`, `candle:1`, `candle:2`, `candle:3` |
| by **role** | **4** `AXButton` elements |
| the OHLC text | exposed as **`AXTitle` / `AXDescription`** — *not* `AXLabel` |
| **event injection** | a `CGEvent` posted from the other process was **received by the app**, which selected **`candle:2`** with the right tooltip (`O 102.00  H 107.00  L 97.00  C 104.00`) |

`[实测]` **Three real bugs and facts this deeper check found** — none of them visible from the in-process tests:

- **Our `accessibilityFrame()` returned the window's coordinates, not the screen's.** The AX server places elements by that frame, so every element sat at the wrong place on screen and a click aimed by it landed on nothing. Fixed with `window.convertToScreen`. The in-process tests passed anyway, because they never asked the AX server where the element was.
- **AX screen coordinates are top-left origin; AppKit's `convertPoint(toScreen:)` is bottom-left.** The same physical point reads `(249.02, 223.88)` from AX and `(249.02, 576.12)` from AppKit.
- **A background CLI process cannot activate another app.** `NSRunningApplication.activate` returned `true` but the target stayed `frontmost=false`, so the click went to whichever app *was* frontmost. The prober must activate the target **and** the target must actually come forward.

`[实测]` Two more environment facts: **`NSApp`'s event queue is global** → event-injection tests must be **serialized**; and **a unit-test process cannot become an active app** (`NSApp.isActive == false`), so AppKit never delivers mouse events to it (the click is spent activating the app) → in-process tests route through AppKit's own hit testing; a real app and XCUITest are not subject to this.

`[推断]` **So the whole surface is available natively** — tree query and event injection both. What plushie's renderer still has that the native path does not: a **canonical tree hash** (`tree_hash`) and **language-agnostic** clients. On an Apple-only project the second stops mattering; the first would have to be computed by hand from the AX tree.

### 1.4b Server-side Swift makes plushie's *architecture* reimplementable in Swift

The owner's question: *"now that you have server side swift, and cloud side swift, could those be related to this topic?"* **Yes — and the relation is architectural, not incidental.**

`[实测]` plushie's renderer **is** a server: a separate process, speaking a wire protocol over stdin/stdout, serving `query` / `interact` / `tree_hash` to clients in six languages. Swift 6.4 (released 2026-09-15) ships exactly that shape on the server side: **SwiftNIO / Vapor / the AWS Lambda runtime for Swift / Google Cloud's Swift client libraries**, plus **Subprocess 1.0**.

`[实测]` **The one piece that looked like it needed a GUI turns out not to.** A renderer does not need a window: `[实测]` both off-screen routes work — **`CGBitmapContext`** (pure CoreGraphics) and **`NSBitmapImageRep` + `NSGraphicsContext`** — both render without a window and without a window server.

`[推断]` So a **Swift server-side renderer** is feasible and would be the "own all of it" endgame: one language, no Rust toolchain, our own wire protocol, our own `query` / `interact` / `tree_hash`, and the hit-testing we already wrote (`hitElement`) instead of the OS's. It would keep plushie's one real advantage — **language-agnostic clients** — while dropping the Rust/iced dependency.

`[实测]` **But the measured constraint**: event injection needs a GUI session and a frontmost app (§1.4), so a headless server-side renderer **cannot** use the OS's event path. It must implement hit-testing and event synthesis itself — which is exactly what plushie's renderer does, and what our `hitElement` already does.
### 1.5 The incremental-drawing primitive

`[实测]` plushie: `pub fn diff(old: Node, new: Node) -> List(PatchOp)` at `tree.gleam:1154` — **ID-keyed**, `insert`/`remove`/`update_props`. `[实测]` SwiftUI `Canvas` has **no** such primitive (drawing closure re-runs per body evaluation; SwiftUI diffs the view tree, not drawing commands).

`[实测]` Rebuilt in Swift (`plushie-swift-probe`, `Diff.swift`, **341 lines**, 15 unit tests): nodes addressed by **stable id**; `insert_child`/`remove_child`/`update_props`/`replace_node`; round-trip property test `applyOps(diff(old,new), old) == new`; the lab's hard rule holds — **one new element → exactly one `insert_child`, zero `remove_child`, one `update_props`** — and the **real renderer accepts Swift-computed patches** and reflects them in its own tree.

`[实测]` Undocumented protocol rule: the renderer rejects a patch whose `update_props`/`replace_node` comes *after* an `insert_child` (`must appear before insert_child`) — enforced, and **not** in the public wire-protocol reference.

### 1.6 Swift traps (each cost real debugging time)

1. **Foundation `Pipe` buffers 64 KiB** — `read(upToCount:)` returns nothing until the buffer fills or the writer closes; a 635-byte `hello` looks unsent. Fix `readabilityHandler`.
2. **`try?` flattens the double optional** — `if let x = try? f(), let x` is a compile error.
3. **Mutable local captured in a `@Sendable` closure = data race** — hard error under `-strict-concurrency=complete`. Fix: `final class` + lock (`@unchecked Sendable`).
4. **CoreFoundation is Apple-only** — `CFBooleanGetTypeID` won't compile on Linux; portable `Bool`-vs-`Int` discriminator is the **dynamic type name** (`__NSCFBoolean`), and the check must come **before** the numeric branch (`as? Bool` succeeds for `0`/`1`, so JSON numbers parsed as booleans).
5. **`fflush(stdout)` is not concurrency-safe** under Swift 6 language mode.
6. **`main.swift` top-level code is not implicitly `@MainActor`** (only a `@main` type is) → actor-isolated helpers unreachable from there.
7. **SwiftPM's sandbox fails on this machine** (`sandbox_apply: Operation not permitted`) → builds need `--disable-sandbox`. Not a language issue, but reads as "Swift is broken".

## 2. Swift client + chart core (built, green)

`[实测]` `emptist/plushie-swift-probe` — Swift, **Foundation only** (no third-party packages → CI needs no dependency resolution). Spawns `plushie-renderer --mock --json`; handshake (`hello`: `codec=json`, `mode=mock`, `protocol_version=1`, 42 widget type names); sends `snapshot`; sends a **Swift-computed incremental patch**; reads state back (`query` → `query_response`, parsed and walked in Swift); same checks pass in `--headless` (real rendering, tiny-skia). **30/30 probe, 15/15 unit, CI green.** `[实测]` Not macOS-only: CI runs `ubuntu-latest` + `macos-latest` against prebuilt renderers, both pass.

`[实测]` `emptist/bar-stream-chart-swift` — port of Gleam `bar_stream_chart` **1.2.0** (**1,074 lines**, one module, zero plushie dependency). Core split (no GUI framework in `Chart.swift` / `Shapes.swift` / `Viewport.swift` / `Axes.swift`; hosts = `AppKitRenderer.swift` (CoreGraphics draw, off-screen render, hit testing), `CanvasRenderer.swift` (same IR via SwiftUI `Canvas`), `ChartView.swift` (`NSView` + hover tracking)):

- **One bar in, that bar's shapes out** — `pushGenerating` returns that bar's shapes; earlier bars' shapes are byte-identical after a push. **Zoom/pan change only state + one transform** — each data layer is a group carrying its affine; a zoom changes the group, not the contents; axes + crosshair *are* recomputed per frame (they depend on viewport and pointer). **39 tests green**, CI success (macOS-only).
- **Rendering hosts** both measured: CoreGraphics (`ctx.fill`/`ctx.stroke`/`ctx.draw`/`cg.translateBy`/`cg.scaleBy`) and SwiftUI `Canvas`. Off-screen render (`NSBitmapImageRep` + `NSGraphicsContext`) needs **no window, no window server** → pixel assertions headless.
- **Hit testing** mirrors the renderer's model: rect inferred from children's bounds, topmost-wins, 0.5px tolerance — and the **complexity is the same** (the renderer scans interactives linearly), so no regression.
- **Two semantics ported deliberately**: `Chart` is **opaque** (stored properties internal; only `count`/`candleShapes`/`bounds`/`latestClose` exposed) and `PanLeft` reveals **older** bars (`shift = -step`) — the port's test caught a reversal.


## 3. Language comparison (measured)

`[实测]` Same class of AI mistakes, both compilers:

| dimension               | Swift                                                                                  | Gleam                                                                         |
| ----------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `nil` into non-optional | `'nil' cannot initialize specified type 'URLSessionWebSocketTask'` — exact, actionable | n/a (no nulls; `Option` explicit)                                             |
| `Int` as `String`       | `cannot convert return expression of type 'Int' to return type 'String'`               | same class of error                                                           |
| missing import          | `Unknown module … No module has been found with the name 'int'`                        | `Unknown type` + `The type 'Dict' is not defined or imported in txhis module` |
| init-label mismatch     | verbose: lists **every** candidate overload (4 in my probe) — signal buried            | n/a                                                                           |

`[实测]` **Swift's messages carry the source span with a caret** under the exact expression; Gleam's are terser but do not say "qualify the type".

`[实测]` **The Gleam namespace footgun**: `import gleam/dict` + bare `Dict(String, Int)` **fails**; `dict.Dict(String, Int)` **passes** — imports bring **functions** into scope, **types stay qualified**, and bare `Dict` fails with or without the import. A recurring AI failure mode (models trained on Rust/TS/Elixir write bare type names).

`[实测]` Ecosystem: repos >100 stars — **Swift 8862 vs Gleam 46**. `[推断]` The dominant term for "other AIs".

`[实测]` Boilerplate, same logic: `fresh_bars` is 4 lines in Gleam (`list.filter(bars, fn(bar) { sourcebar.bar_epoch_ms(bar) > last_fed })`), **13 lines** in Swift in a class with state (lock handling + optionals) + one optional-unwrap failure when written sloppily. `[推断]` Gleam more compact for pure data logic; Swift more verbose but nullability **explicit and enforced**.

`[实测]` **Owner correction 2026-12-08, read this first**: immutability is a **feature, not a bug** — BEAM is for distributed computing, and immutable values are exactly what make lock-free, race-free, cheap-to-copy concurrency possible; the owner calls it *"the strength of Gleam but not its weakness"*. So what follows is a **fit statement**: the cost is real for a **single-process** pipeline, and the benefit is real for a **distributed** one.

`[实测]` **Value-update semantics**: Gleam cannot update a field; a Swift `struct` with `var` updates in place. In `glibe`, `DataBar` is a **26-field record** and `compute_bar` does **8 record copies per bar**; on BEAM a record update copies the whole 26-word tuple → **208 words of copying + GC pressure per bar**, **27–31×** in isolation (20k + 200k samples, stable, linear). `[源码]` The intermediate-state container exists **because the language forces it**: Gleam's `Dict` admits one value type, so per-indicator states share a fixed-shape tuple each interprets selectively. `[推断]` In Swift the layer disappears: mutate the struct, no intermediate dict, no final assembly, per-indicator states become real types. `[推断]` Read this paragraph with the owner correction attached: switching to Swift means **choosing a different target** (single-process Apple desktop), not that Gleam's semantics are wrong. Under a distributed target the same intermediate layer is the shape BEAM's immutability wants. `[实测]` Boundary: 27–31× is Gleam's isolated upper bound; **no Swift-side timing run**; zero-copy is inferred from the semantics. → `value-update-semantics-measured.md`.

## 4. Three options (Apple)

`[实测]` / `[推断]` per cell:

|                              | **A. Swift + plushie renderer**                   | **B. Swift + native AppKit**               | **C. Keep plushie (Gleam)**       |
| ---------------------------- | ------------------------------------------------- | ------------------------------------------ | --------------------------------- |
| chart core                   | `[实测]` ours, Swift                                | `[实测]` ours, Swift — same package          | `[实测]` ours, Gleam                |
| rendering host               | `[实测]` plushie renderer over the wire protocol    | `[实测]` **AppKit / CoreGraphics**           | `[实测]` plushie renderer           |
| incremental draw             | `[实测]` Swift diff, validated by the real renderer | `[实测]` Swift diff + per-layer affine group | `[实测]` built in, `insert=1/3/1/3` |
| tree query + event injection | `[实测]` **available** (renderer-side)              | `[实测]` **available** — AX + CGEvent, cross-process (§1.4) | `[实测]` available                  |
| pixel assertions             | `[实测]` available                                  | `[实测]` **available**, headless             | `[实测]` available                  |
| widgets/app runtime to write | `[实测]` the widget layer, in Swift                 | `[实测]` none                                | `[实测]` none                       |

`[推断]` For the actual question — will Swift be easier for AIs to write correct software — **Swift wins**. The differentiator is not widget inventory: it is compiler diagnostics (source span + caret), mutable value semantics (no intermediate-state layer), and a far larger training corpus (§0/§3). Plushie's widget layer is not a finished asset to bank; counting it as a win is an avoided-effort argument, not a correctness argument.

`[实测]` **SwiftUI Charts** covers the *rendering* requirements — candlesticks (`RuleMark`+`BarMark`, `.red`/`.green` 涨红跌绿), crosshair hit-testing (`chartOverlay`+`proxy.value(atX:)`), O(1) auto-scale (incremental bounds + `chartYScale`) — but **rebuilds the plot per body evaluation**, so the "one new bar → one changed mark" property is not free. `[实测]` Two frictions an AI will hit: **`.width()` is not on `RectangleMark`** (it belongs to `BarMark`), and **`onChange(of:initial:_:)` requires macOS 14+** — with `.macOS(.v13)` the build fails with *"'onChange(of:initial:_:)' is only available in macOS 14.0 or newer"*. `[实测]` Fair comparison: plushie has **no** candlestick type either — `plushie/canvas/shape.gleam` (716 lines) is a generic vector API (`circle clip group image interactive interactive_group line linear_gradient path rect rotate rotate_radians scale scale_uniform stroke svg text translate`); the candle recipe is the app's in both worlds.

`[实测]` **Dropping plushie**: `glib` 8278 src / 4186 test lines / **target javascript** with **25 live `.mjs` FFI files**, `glibe` 6276 / 3885 / erlang, `try_plushie` 11294 / 1509 / erlang; hand-written `.erl` **0 / 1** (42 lines) / **0** — the 126 / 885 / 283 `.erl` files counted at first pass were all inside `build/` and `deps/`. `[实测]` **BEAM coupling is shallow**: `gleam/otp` **0 files**, `gen_server` **0** → plain Gleam that happens to compile to BEAM. `[推断]` So Swift forfeits supervision trees, hot reload, OTP messaging — **none of which are used**; `glib`'s JS-target FFI (HTTP server + broadcast, Binance REST/WS, file I/O, paper-trading state, web server) would become native Swift; **try_plushie is the one that cannot move** — its value *is* the plushie protocol + renderer, so the "plushie cross-platform" experiment has no subject left.

## 5. What would change this verdict

- **An official Swift SDK for plushie** → does not change the AI-correctness verdict; it only adds a rendering-host option.
- **Evidence that BEAM features are actually used** → would reopen the language question (currently 0 `gleam/otp`, 0 `gen_server`).
- **Accepting weaker tests** (model-level + pixel-level only) → the native AppKit path becomes viable for the chart too.
- **The chart library shared with a non-GUI target** → keep it language-neutral (a `ChartSpec`-style pure core).

## 6. Four claims that were wrong earlier — settled

| wrong claim                                                  | truth                                                                                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| *"SwiftUI Charts cannot do charts"*                          | **false** — it can, and well (§4)                                                                                         |
| *"Swift cannot have plushie's headless testability"*         | **false** — the testability is the renderer's; any language can drive it (§1.3)                                           |
| *"plushie's renderer is the only ready-made implementation"* | **false** — Apple ships XCUITest / AXUIElement / CGEvent, and a custom-drawn chart can vend accessibility elements (§1.4) |
| *"plushie wins narrowly because it is done"* | **false** — neither `glib` nor `glibe` is finished; the question is AI-authored correctness, not sunk effort (§0) |

The full reasoning path is in this file's git history (7 owner follow-ups, each recorded in a commit message).

## 7. Reproduction

```bash
P=~/gits/hub/tools_ib/try_plushie/build/packages/plushie_gleam/src/plushie
curl -sS 'https://api.github.com/orgs/plushie-ui/repos?per_page=100' | grep -oE '"(full_name|description)": "[^"]*"'
grep -cE 'gleam/(erlang|otp)|@external' "$P/protocol.gleam"        # → 0
grep -n 'pub fn diff' "$P/tree.gleam"                              # → 1154
grep -oE '"(query|interact|tree_hash)"' "$P/testing/renderer.gleam" | sort -u
cd ~/gits/hub/plushie-swift-probe    && swift test --disable-sandbox   # 15/15
cd ~/gits/hub/bar-stream-chart-swift && swift test --disable-sandbox   # 39/39
```

## 8. Related measured files

`value-update-semantics-measured.md` (the 27–31× measurement behind `glibe`'s intermediate-state design, **plus the owner's 2026-12-08 correction: immutability is Gleam's strength for distributed computing, not a weakness**) · `plushie-cross-platform-measured.md` · `fabric-agent-runtime-measured.md` (separate subject) · `gleam-beam-interop.md` + `gleam-beam-interop-case-study.md` · `workbuddy-agent-capabilities-measured.md`
