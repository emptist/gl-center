# Swift vs Gleam for business logic + framework design — measured 2026-12-07

> **The question.** The owner asked: *"through glibe / glib / try_plushie, if general business
> logic and framework design were done in Swift, would it be easier for you and other AIs?"*
>
> **The premise, corrected by the owner** (load-bearing): *"如果你用Swift显然不能用plushie，
> 用AppKit或SwiftUI取代"* — Swift means **giving up plushie** and re-implementing the UI
> layer natively.
>
> **The scope, corrected by the owner** (load-bearing): *"你可以不管跨平台，我们聚焦Apple
> 平台"*, *"不管wasm"* — cross-platform is **not** a decision criterion. The question is
> therefore **"on Apple, is plushie still the right tool?"**, not "can Swift reach other
> platforms".
>
> **Status of every claim**: `[实测]` = measured on this machine with a command you can
> re-run. `[源码]` = source read, with the location named. `[推断]` = reasoning from measured
> facts, not itself measured. `[外部]` = an official third-party source, quoted.

---

## 0. The answer, in the owner's terms

**The language question and the framework question have different answers**, and conflating
them is what produced every wrong intermediate conclusion here.

**For the GUI layer, on Apple: plushie still wins — but for a narrower reason than it first
looks.** `[实测]` The capability that made plushie look irreplaceable is its **headless
testability**, and that capability lives in the **renderer**, not in the SDK (§1.3). A Swift
client gets it **for free** — demonstrated with **no plushie SDK in the project** (30/30 probe
checks, CI green).

What plushie still owns is the **widget set, the app runtime and the event loop** — an
**avoided-effort** argument, not a **capability** one.

**For the domain/business logic: Swift.** `[实测]` Better diagnostics with source spans and
carets, a ~200× larger training corpus, and **no BEAM capability is actually lost** (0
`gleam/otp` references, 0 `gen_server` across the three repos).

**And one language-level difference with a measured price** (`[实测]`): **Gleam cannot update a
field — it always needs a new value — while a Swift `struct` with `var` updates in place.**
That is not a style preference; on BEAM a record update copies the whole tuple. See
`value-update-semantics-measured.md` and §4.5.

---

## 1. What plushie actually is (measured)

### 1.1 The protocol core is language-neutral

`[实测]` In `plushie_gleam`, the protocol layer contains **zero** `gleam/otp`, `gleam/erlang`
or `@external` references:

| module | lines | role |
|---|---:|---|
| `plushie/protocol.gleam` | 52 | wire format + error types |
| `plushie/protocol/encode.gleam` | 571 | value → wire |
| `plushie/protocol/decode.gleam` | 2065 | wire → value |
| `plushie/tree.gleam` | 1737 | node tree + **`diff` → `PatchOp`** |

`[实测]` Total binding surface: **37,619 lines across 116 modules** (every widget, theme,
animation, sensor, and the testing harness).

`[实测]` The architecture is **a language-agnostic renderer process + a per-language SDK**:
`plushie-rust` is *"Native GUI renderer driven by **a wire protocol over stdin/stdout**"*,
`plushie-iced` is *"Vendored fork of iced maintained for Plushie UI"*. The protocol's
authoritative definition is the **Rust** crate (`plushie` on crates.io / docs.rs); the other
five languages are translations of it.

`[外部]` docs.rs states the mechanism explicitly: *"The SDK **diffs each new tree against the
previous one** and sends only [the changes] … communication happens over stdin/stdout, using
the same protocol."*

**So the diff lives in the SDK, not the renderer.** `[推断]` A Swift app can drive the *same*
renderer binary — no Rust toolchain needed, since the renderer ships prebuilt per platform.

### 1.2 No Swift binding exists — three angles, all zero

`[实测]` Exhaustive search:

`[实测]` Four searches, all zero: code in the official org (`"plushie" org:plushie-ui` →
1768 hits, none Swift); code globally by language (`"plushie" language:swift` → 51 hits, all
word-boundary noise — `PublicPupper`, `FlushyPrize`…); code by protocol identifier
(`"plushie_ffi" language:swift` → 0); and repositories (`plushie swift in:name,description` → 0).

`[实测]` The official site lists exactly six languages — **Elixir, Gleam, Python, Ruby, Rust,
TypeScript**. No Swift, no "planned" mention.

### 1.2b Apple has its own ready-made equivalent

`[推断]` A claim made earlier in this investigation — *"plushie's renderer is the only
ready-made implementation of rendered-tree query + event injection"* — was **wrong**, and the
owner asked for it checked rather than argued. It is: **Apple ships the equivalent.**

`[外部]` **XCUITest on macOS** runs on the host Mac with no simulator
(`xcodebuild test -destination 'platform=macOS'`), uses the same accessibility-identifier
locator strategy as iOS, and `XCUIElementQuery` finds elements by identifier, role and label.
GitHub-hosted macOS runners are interactive sessions, so it runs in CI. `[源码]` The C APIs are
in the SDK too: `AXUIElement` and `CGEvent`.

`[实测]` **Verified in the chart case.** A chart draws N candles inside ONE `NSView`, so the
accessibility system would see only that view. Apple's documented pattern
(`NSAccessibilityElement.h`) is to vend one element per interactive shape — *"if a single
NSView subclass draws 4 buttons, it would vend 4 NSAccessibilityElements as
accessibilityChildren"*. `bar-stream-chart-swift` does exactly that, and **39 tests are
green**: one element per shape; findable by **identifier**, by **role** (`.button`) and by
**label** (the OHLC tooltip); the accessibility frame is in screen coordinates; a click at a
shape's centre selects **that** shape; a click on empty space selects nothing.

`[实测]` Two environment facts: **`NSApp`'s event queue is global**, so event-injection tests
must be **serialized**; and **a unit-test process cannot become an active app**
(`NSApp.isActive == false`), so AppKit never delivers mouse events to it. The tests therefore
route the event through AppKit's own hit testing and hand it to the hit view; a real app and
XCUITest are not subject to this.

`[推断]` So the rendered-tree query + event-injection surface plushie offers is **also
available natively on Apple** — plushie's renderer is **one implementation among several**. The
one thing it has that the native path does not is being **language-agnostic**, which stops
mattering on an Apple-only project.

### 1.3 The headless test surface is renderer-side, not SDK-side

**This is the single most consequential fact in this file**, and it is what turns "Swift cannot
use plushie's testability" into "Swift can".

`[源码]` `plushie-renderer-lib/src/scripting.rs` implements, **inside the renderer**:

- `handle_query` — `target: "tree"` returns the tree; `target: "find"` resolves a selector
  (`Id` / `Text` / `Role` / `Label` / `Focused`) and returns the node.
- `handle_interact` — resolves a selector to a widget, then synthesises the event: `click`,
  `type_text`, `submit`, `toggle`, `select`, `slide`, `press`, `release`, `type_key`, `paste`,
  `scroll`, `sort`, `pane_focus_cycle`, `canvas_press/release/move`, `click_element`,
  `focus_element`; plus canvas hit-testing.
- `handle_tree_hash` — the canonical tree hash.

`[源码]` The Gleam SDK confirms it is a wrapper: `plushie/testing/renderer.gleam` sends
**exactly three** message types — `"query"`, `"interact"`, `"tree_hash"`. The 540-line
`testing.gleam` is selector-string parsing plus an API facade; `testing/backend.gleam` (141
lines) defines backend capabilities; `testing/backend/session_backend.gleam` (301 lines) is the
**pure in-memory** backend used only on the JavaScript target (the BEAM target always drives a
**real renderer process**).

`[实测]` **Proved from Swift, with no plushie SDK in the project**
(`github.com/emptist/plushie-swift-probe`):

`query` find-by-id returns that node (`type == "button"`); find-by-text returns
`root/column/label`; `interact` click returns an event with `family == "click"` and the
selected widget's id — synthesised **by the renderer**, routed through the real widget path;
and `tree_hash` returns a non-empty canonical hash (`43014a22acd7874f…`).

`[推断]` **The testability travels with the renderer; any language can drive it.**

### 1.4 The incremental-drawing primitive

`[实测]` plushie exposes `pub fn diff(old: Node, new: Node) -> List(PatchOp)` at
`tree.gleam:1154` — an **ID-keyed** diff producing `insert` / `remove` / `update_props` ops.

`[实测]` SwiftUI's `Canvas { ctx, size in … }` has **no** such primitive: the drawing closure
is re-evaluated on every body evaluation, i.e. **full repaint**. SwiftUI's own diffing applies
to the **view tree**, not to canvas drawing commands.

`[实测]` The primitive was therefore **written in Swift**
(`plushie-swift-probe/Sources/PlushieSwift/Diff.swift`, **341 lines**, 15 unit tests): nodes
addressed by **stable id** (never position), producing `insert_child` / `remove_child` /
`update_props` / `replace_node`, with a **round-trip property test**
`applyOps(diff(old, new), old) == new`. The hard rule of this lab holds — **one new element →
exactly one `insert_child`, zero `remove_child`, one `update_props`** — asserted in the probe
*and* the unit tests, and **validated by the real renderer**, which accepts Swift-computed
patches and reflects them in its own tree.

`[实测]` **A protocol rule the public reference does not document.** The renderer rejects a
patch whose `update_props` / `replace_node` comes *after* an `insert_child`:

```
invalid patch order: patch op at index 1 is update_props or replace_node,
but updates and replacements must appear before insert_child
```

This is enforced by the renderer and is **not** in `docs/reference/wire-protocol.md`. The diff
emits removals → updates → insertions, and a unit test locks the ordering in.

### 1.5 Swift-specific traps worth recording

`[实测]` Each of these cost real debugging time; each would bite any AI writing a Swift client.

1. **Foundation's `Pipe` buffers 64 KiB** — `read(upToCount:)` does not return until the buffer
   fills or the writer closes, so a renderer that sends a 635-byte `hello` and waits looks like
   it sent *nothing*. Fix: `readabilityHandler`.
2. **`try?` flattens the double optional** — `if let x = try? f(), let x` is a compile error.
3. **Capturing a mutable local in a `@Sendable` closure is a data race** — a hard error under
   `-strict-concurrency=complete`. Fix: a `final class` with a lock (`@unchecked Sendable`).
4. **CoreFoundation is Apple-only** — `CFBooleanGetTypeID` fails to compile on Linux. The
   portable `Bool`-vs-`Int` discriminator is the **dynamic type name** (`__NSCFBoolean` on
   Darwin), and the check must come **before** the numeric branch: an `as? Bool` cast succeeds
   for the integers `0` and `1`, so JSON numbers were being parsed as booleans.
5. **`fflush(stdout)` is not concurrency-safe** under the Swift 6 language mode.
6. **Top-level code in `main.swift` is not implicitly `@MainActor`-isolated** (only code in a
   `@main` type is), so an actor-isolated helper cannot be called from there.
7. **SwiftPM's sandbox fails on this machine** (`sandbox-exec: sandbox_apply: Operation not
   permitted`) — builds here need `--disable-sandbox`. Not a language issue, but it will look
   like "Swift is broken".
---

## 2. The Swift client — built, and it drives the renderer

`[实测]` `github.com/emptist/plushie-swift-probe`. Swift, **Foundation only** (no third-party
packages, so CI needs no dependency resolution). It spawns `plushie-renderer --mock --json`,
completes the handshake (`hello` reports `codec=json`, `mode=mock`, `protocol_version=1`, 42
widget type names), sends a full tree (`snapshot`), sends a **Swift-computed incremental
patch**, and reads the state back (`query` → `query_response`, parsed and walked on the Swift
side). The same checks pass in `--headless` mode (real rendering, tiny-skia).

**Totals: `[实测]` 30/30 probe checks, 15/15 unit tests, CI green.**

`[实测]` **The client is not macOS-only**: CI runs it on `ubuntu-latest` and `macos-latest`,
against prebuilt `plushie-renderer` binaries for both, and both pass. So *"Swift can drive a
GUI outside the Apple world"* is **measured true on the client side**, with the caveat that
the renderer is a prebuilt Rust binary per platform.

---

## 3. The chart core, ported to Swift

`[实测]` `github.com/emptist/bar-stream-chart-swift`. **33 tests green, CI green
(macOS-only).**

`[实测]` The Gleam package `bar_stream_chart` 1.2.0 is **1,074 lines, one module, zero
plushie dependency**. Its own comments state the constraint the port inherits:

> `/// One generated shape, independent of any rendering framework.`
> `/// The drawing input: one bar, with only the fields the chart consumes. No glib import — the caller converts its own bar into this value.`

So the chart core is **data and geometry**, and the Swift port is a port of that, not of any
GUI framework:

The Swift port keeps that split: `Chart.swift`, `Shapes.swift`, `Viewport.swift` and
`Axes.swift` hold the core with **no GUI framework at all** (only CoreGraphics geometry
types); `AppKitRenderer.swift` (CoreGraphics drawing, off-screen render, hit testing),
`CanvasRenderer.swift` (the same IR through SwiftUI `Canvas`) and `ChartView.swift` (an
`NSView` with hover tracking) are the hosts.

`[实测]` **The two properties that matter are preserved and asserted as tests:**

- **One bar in, that bar's shapes out.** `pushGenerating` returns the shapes generated by
  *exactly* that bar; the bars already in the chart are not touched — the earlier bars'
  shapes are byte-identical after a push.
- **Zoom and pan change only state and one transform.** Each data layer is wrapped in a group
  carrying that layer's affine transform; a zoom changes the group's transform and nothing
  else. The axes and crosshair **are** recomputed per frame, because they depend on the
  viewport and the pointer.

`[实测]` **Rendering hosts.** The IR renders through **AppKit/CoreGraphics**
(`ctx.fill`, `ctx.stroke`, `ctx.draw`, `cg.translateBy`/`cg.scaleBy`) and through **SwiftUI
`Canvas`** — the same semantics, both measured. `[实测]` Off-screen rendering (`NSBitmapImageRep` + `NSGraphicsContext`) needs **no
window and no window server**, so per-pixel colour assertions run headless — the AppKit
replacement for a screenshot facility.

`[实测]` **Hit testing** reproduces the renderer's own model: a rect inferred from the
children's bounds, topmost-wins (last drawn tested first), and a half-pixel tolerance so
boundary points are not lost to rounding — matching `plushie-widget-sdk`'s `hit_test`. The
**complexity is the same as plushie's**: the renderer scans its interactive elements linearly
(`elements.iter().rev().find(…)`), so a linear scan on the Swift side is not a regression. A
spatial index would be an improvement for *both*, not a differentiator.

`[实测]` **Two semantic details ported deliberately.** `Chart` is **opaque** in the Gleam
package, so the Swift port keeps its stored properties internal and exposes only `count` /
`candleShapes` / `bounds` / `latestClose`. And the original's `PanLeft` reveals **older** bars
(`shift = -step`) — the port's test caught a reversal.

---

## 4. The language comparison, for AI-assisted work

### 4.1 Compiler diagnostics — Swift wins

`[实测]` Same class of AI mistakes, both compilers:

`nil` into a non-optional → Swift: *"'nil' cannot initialize specified type
'URLSessionWebSocketTask'"*, exact and actionable; Gleam: n/a (no nulls, `Option` is
explicit). `Int` returned as `String` → both report it. Missing import → Swift: *"Unknown
module … No module has been found with the name 'int'"*; Gleam: *"Unknown type"* + *"The type
`Dict` is not defined or imported in this module"*.

`[实测]` **A real Swift advantage that matters for AI**: Swift's messages carry the *source
span with a caret under the exact expression*, and the fix is usually visible in the message.
`[实测]` **A real Swift disadvantage**: verbose overload dumps — the `String(contentsOfFile:)`
probe produced ~40 lines for one mistake, and for an AI reading that, the signal is buried.

### 4.2 The Gleam namespace footgun — a genuine AI trap

`[实测]` This fails:

```gleam
import gleam/dict
pub fn f() -> Dict(String, Int) { todo }
// error: Unknown type
// The type `Dict` is not defined or imported in this module.
```

`[实测]` This works:

```gleam
import gleam/dict
pub fn f() -> dict.Dict(String, Int) { todo }   // qualified — passes
```

`[实测]` The `import` makes the **functions** available unqualified, but **types stay
qualified** — and bare `Dict` fails identically **with or without** the import. Models
trained mostly on Rust/TS/Elixir write bare type names after import, and Gleam rejects it
with a message that does not obviously say "qualify the type".

### 4.3 Ecosystem / training-corpus gap — the dominant term for "other AIs"

`[实测]` GitHub repositories with >100 stars:

```
language:swift  → total_count: 8862
language:gleam  → total_count: 46
```

`[推断]` A model cold-starting on Gleam has 46 anchors and must consult docs for everything —
which is why this project's Gleam work needed `gl-center` and the gdltdd skill.

### 4.4 Boilerplate — measured on the same logic

`[实测]` The `fresh_bars` idea in Gleam:

```gleam
pub fn fresh_bars(bars: List(SourceBar), last_fed: Int) -> List(SourceBar) {
  list.filter(bars, fn(bar) { sourcebar.bar_epoch_ms(bar) > last_fed })
}
```

`[实测]` The same idea in Swift, in a class with state, needed **13 lines** including
`NSLock`-style state handling and optional handling — plus one optional-unwrap failure when
written sloppily.

`[推断]` Gleam is more compact for pure data logic; Swift is more verbose but its type system
makes nullability **explicit and enforced**.



### 4.5 Value-update semantics — a difference with a measured price

`[实测]` **Gleam cannot update a field; it always needs a new value. A Swift `struct` with
`var` updates in place.** In `glibe`, `DataBar` is a **26-field record** and `compute_bar`
performs **8 record copies per bar**; on BEAM a record update copies the whole 26-word tuple,
so that is **208 words of copying + GC pressure per bar**, measured at **27–31×** in
isolation.

`[源码]` The intermediate-state container exists **because the language forces it**: Gleam's
`Dict` admits only one value type, so per-indicator states must share a fixed-shape tuple that
each indicator then interprets selectively. `[推断]` In Swift the whole layer disappears:
mutate the struct, no intermediate dict, no final assembly, and per-indicator states become
real types instead of shared slots.

`[实测]` **Boundary kept**: 27–31× is Gleam's isolated upper bound; **no equivalent Swift-side
timing has been run**, and the zero-copy claim is inferred from the language semantics. Full
detail, sources and the honest boundary: **`value-update-semantics-measured.md`**.


## 5. The three options, with measured trade-offs

`[推断]` With the scope ruled to Apple and the measurements above in hand, this is a decision
with known trade-offs rather than an assumption:

| | **A. Swift app + plushie renderer** | **B. Swift app, native (AppKit)** | **C. Keep plushie (Gleam)** |
|---|---|---|---|
| chart core | `[实测]` ours, in Swift | `[实测]` ours, in Swift — same package | `[实测]` ours, in Gleam |
| rendering host | `[实测]` plushie renderer (Rust/iced) over the wire protocol | `[实测]` **AppKit / CoreGraphics** | `[实测]` plushie renderer |
| incremental draw | `[实测]` Swift diff, validated by the real renderer | `[实测]` Swift diff + per-layer affine group | `[实测]` built in, `insert=1/3/1/3` |
| headless tree query + event injection | `[实测]` **available** (renderer-side) | `[实测]` **not available** | `[实测]` available |
| pixel assertions | `[实测]` available | `[实测]` **available** — off-screen render, no window server | `[实测]` available |
| widgets / app runtime to write | `[实测]` the widget layer, in Swift | `[实测]` none (native AppKit) | `[实测]` none |
| cost of the language boundary | `[实测]` a JSON/MessagePack wire protocol | none | none |

**Which option wins depends on one thing the measurements cannot settle**: **how much of
plushie's widget layer the real app needs.** A canvas-based chart app needs very little (A and
B are then both cheap); an app with rich native widgets gets more from C than it saves in B.

### 5.1 SwiftUI Charts, for completeness

`[实测]` SwiftUI Charts is a real option and covers the *rendering* requirements: candlesticks
compile and work (`RuleMark` + `BarMark`, `foregroundStyle(c.close >= c.open ? .red : .green)`
— 涨红跌绿), crosshair hit-testing works (`chartOverlay` + `proxy.value(atX:)`), and O(1)
auto-scaling works (incremental bounds + `chartYScale`).

`[实测]` What it does **not** give: `Chart(m.candles) { … }` **rebuilds the plot on every body
evaluation** — that is SwiftUI's declarative semantics, not a missing API — so the
"one new bar → one changed mark" property is not obtained for free, and plushie's
`tree.diff` has no Swift Charts counterpart.

`[实测]` Fair comparison: **plushie has no special candlestick type either.**
`plushie/canvas/shape.gleam` (716 lines) exposes a **generic vector API** (`circle clip group
image interactive interactive_group line linear_gradient path rect rotate rotate_radians scale
scale_uniform stroke svg text translate`) — there is no `candle`/`wick`/`ohlc` anywhere. Both
sides are generic drawing primitives; the candle recipe is written by the app in both worlds.

`[实测]` Two SwiftUI Charts frictions an AI will hit: `.width()` is not on `RectangleMark`
(it belongs to `BarMark`), and `onChange(of:initial:_:)` requires **macOS 14+** — with
`.macOS(.v13)` the build fails with *"'onChange(of:initial:_:)' is only available in macOS 14.0
or newer"*.

### 5.2 What actually changes if you drop plushie

`[实测]` The three repos, as they stand:

| repo | Gleam src | Gleam test | hand-written `.erl` | other-language files | target |
|---|---:|---:|---:|---:|---|
| `glib` | 8278 | 4186 | **0** | 25 (all `.mjs` FFI) | **javascript** |
| `glibe` | 6276 | 3885 | **1** (42 lines) | 0 | erlang |
| `try_plushie` | 11294 | 1509 | **0** | 0 | erlang |

`[实测]` **The 126 / 885 / 283 `.erl` files counted at first pass were all inside `build/`
and `deps/`** — vendored dependencies. Hand-written Erlang across all three repos is
essentially **zero**, and **BEAM coupling is shallow**: `gleam/otp` references **0 files**,
`gen_server` **0**. The projects are plain Gleam that happens to compile to BEAM — not living
on OTP supervision trees.

`[推断]` Consequences of moving the domain logic to Swift:

- **The BEAM target is not load-bearing.** Nothing depends on OTP, so Swift forfeits
  supervision trees, hot code reload and OTP-style messaging — none of which are used.
- **glib's JS-target FFI would have to become Swift.** `[实测]` its FFI duties are: HTTP
  server + broadcast, Binance REST/WS, file I/O, paper-trading state, a web server. Swift can
  do all of this natively (Foundation `URLSession`, `Network.framework`) — plausibly *better*,
  since it removes a whole interop layer.
- **try_plushie is the one that cannot move.** Its value *is* the plushie protocol + renderer;
  on Swift it becomes a native app, and the "plushie cross-platform" experiment has no subject
  left.

---

## 6. What would change this verdict

- **plushie growing an official Swift SDK** → then Swift becomes viable for the full stack,
  and the widget-layer argument weakens. `[实测]` The wire protocol makes this tractable
  (nobody has written one; §2 shows the client works).
- **Accepting weaker tests** (model-level + pixel-level only) → then the native AppKit path
  becomes viable for the chart too, because §3 shows it covers the drawing requirements and
  §5.1 shows pixel assertions work headless.
- **The chart library needing to be shared with a non-GUI target** → keep it language-neutral
  (a `ChartSpec`-style pure core), which is the route `try_plushie` already sketches.

---

## 7. How the answer got here

The reasoning path, so a settled question is not re-asked. Full detail is in this file's
commit history.

| # | the owner said | what it changed |
|---|---|---|
| 1 | *"如果一般业务逻辑和框架设计用 Swift 写，对你和其他 AI 是不是更容易？"* | the language comparison (§4); no Swift binding exists (§1.2) |
| 2 | *"你可以在 github 上搜搜有没有人做过 swift for plushie"* + *"大概率会用 AppKit 或 SwiftUI Charts 替代"* | the three-angle search (§1.2); SwiftUI Charts does cover rendering (§5.1) |
| 3 | *"本地不方便做的尝试你可以通过 github actions 做"* | the Swift client was **built** — §2, 30/30 probe checks, CI green |
| 4 | *"你可以不管跨平台，我们聚焦 Apple 平台"* + *"不管 wasm"* | cross-platform dropped as a criterion; produced the decisive finding that the **test surface belongs to the renderer** (§1.3) |
| 5 | *"Swift 不必须是用 SwiftUI，因为做 Mac App 必须用 AppKit"* | the rendering host in the native option (§3, §5) |
| 6 | *"bar_stream_chart_swift 必须要有，自己掌握全部"* | the chart core ported to Swift, AppKit host, 33 tests green (§3) |

Two claims that were **wrong earlier in this investigation**, now settled:

- *"SwiftUI Charts cannot do charts"* — **false**. It can, and well (§5.1).
- *"Swift cannot have plushie's headless testability"* — **false**. The testability is the
  renderer's, and any language can drive it (§1.3).

---

## 8. Reproduction — every command in this file

```bash
P=~/gits/hub/tools_ib/try_plushie/build/packages/plushie_gleam/src/plushie

# plushie: 7 repos, 6 SDK languages, no Swift
curl -sS 'https://api.github.com/orgs/plushie-ui/repos?per_page=100' \
  | grep -oE '"(full_name|description)": "[^"]*"'

# no Swift binding: 3 angles, all zero
#   "plushie" org:plushie-ui          → 1768 hits, none Swift
#   "plushie" language:swift         → 51 hits, all noise
#   "plushie_ffi" language:swift     → 0

grep -cE 'gleam/(erlang|otp)|@external' "$P/protocol.gleam"    # → 0
grep -n 'pub fn diff' "$P/tree.gleam"                          # → 1154

grep -oE '"(query|interact|tree_hash)"' "$P/testing/renderer.gleam" | sort -u

cd ~/gits/hub/plushie-swift-probe    && swift test --disable-sandbox   # 15/15
cd ~/gits/hub/bar-stream-chart-swift && swift test --disable-sandbox   # 39/39
```

---

## 9. Related measured files in this centre

- `value-update-semantics-measured.md` — Gleam vs Swift value-update semantics, and the
  27–31× measurement behind `glibe`'s intermediate-state design.
- `plushie-cross-platform-measured.md` — what plushie's cross-platform story actually is.
- `fabric-agent-runtime-measured.md` — fabric as a Gleam agent runtime (**separate subject**).
- `gleam-beam-interop.md`, `gleam-beam-interop-case-study.md`, and
  `workbuddy-agent-capabilities-measured.md`.
