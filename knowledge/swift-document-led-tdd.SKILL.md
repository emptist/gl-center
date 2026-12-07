---
name: sdltdd
description: "Swift Document-Led TDD: settle a design as documented protocols before any working body exists; use protocol refinement and conformance errors as the skeleton/gap list, then tests, then one body at a time. For Gleam use gleam-document-led-tdd; for Rust use rust-document-led-tdd."
agent_created: true
---

# SDLTDD — Swift Document-Led TDD

Settle the design **as protocols** before writing a working body. In Swift the
protocol is the skeleton: its requirements are the design, and the compiler's
conformance errors are the unimplemented list. A half-written struct with
`fatalError("todo: …")` is a fallback, not the default prototyping tool.

## Lineage and canonical

- Method source: `gleam-document-led-tdd` (GDLTDD), canonical at
  `/Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`.
- Owner name for this Swift port: **SDLTDD** (2026-12-08).
- Canonical: `/Users/jk/gits/gl-center/knowledge/swift-document-led-tdd.SKILL.md`.
- Hard links: `tools_ai/yourPetLovesYourEyes/docs/SWIFT-GDLTDD.md`,
  `tools_ib/sib/docs/SDLTDD.md`. One inode, no symlink. Edit in place only.
- This file replaces the older EyePet-specific draft: its clippy comparison
  tables, `fatalError`-first stub recipe, file inventories and anecdotal M1–M4
  notes are retired. The Swift-native protocol-first method below supersedes
  them.

## What carries over from GDLTDD unchanged

1. **Document first.** `///` on every protocol, requirement, type, field and
   function. State what the module READS and WRITES; every upstream named
   there is a contract.
2. **Design before bodies.** No working line until the type relations are
   fixed. A working body written early is a guess.
3. **GUI and domain are separated.** Domain code does not import AppKit or
   SwiftUI; it is headless-testable. GUI is an adapter that consumes domain
   contracts.
4. **Three questions for every declaration** — what it does (one concrete
   sentence that can be translated into code), who uses it (a real consumer,
   not a type annotation), why it exists (a citation to the design source,
   not the AI's own wording).
5. **Skeleton review, not after-the-fact documentation.** Re-read the protocol
   tree against the owner's design: is the wording exact, was anything
   invented, does every name have a consumer?
6. **Warnings are signals, never "expected skeleton shape".** Do not silence
   an unused parameter with `_`. In Swift, `-warnings-as-errors` is a fixed
   gate from the first skeleton onward.
7. **Empty-shape tests first.** Bind concrete conformers to explicit generic
   signatures; a signature drift is a compile failure. Record RED.
8. **Fill one body at a time.** Compile after each; repeat to GREEN. Walking
   imports backwards from this module to the top-level type is part of the
   skeleton stage, not a cleanup phase.

## What changes in Swift

### 1. Protocol first, not skeleton struct first

GDLTDD writes typed `todo` skeletons. Swift's native equivalent is a
**documented protocol**. It has no body to guess, it is instantly testable as
a contract, and a conformer's compiler error enumerates exactly what is
missing.

```swift
/// Clock boundary for headless tests. Never reads Date() directly.
protocol ClockProviding {
    /// Current instant, supplied by the owner.
    var now: Date { get }
}
```

`SystemClock` and `FixedClock` are then conformers. Writing them before the
protocol is backwards: the protocol is where the design is settled.

### 2. Refinement instead of one big abstraction

Owner ruling, 2026-12-08. In Gleam, trying to build one big `Broker` module
for several venues makes things worse: strict FP plus immutable records leave
no place for per-venue differences, and an abstraction must cover all of them
at once. The correct Gleam design is a **standalone type per broker**.

Swift's POP allows a familiar shape without the Gleam trap:

- `protocol Broker` holds only what is true for **every** broker.
- `protocol BinanceBroker: Broker` and `protocol IBBroker: Broker` are
  **protocol refinements**; each adds only its own venue-specific requirements.
- Each venue still gets its **own concrete type** conforming to its own
  sub-protocol.
- Shared behaviour goes in `extension Broker` as **opt-in default
  implementation**, not in a base class carrying everyone's fields.

```swift
/// Venue-agnostic boundary — only what is true for every broker.
protocol Broker {
    associatedtype Order
    associatedtype OrderID
    /// Places one order; returns the venue's identifier.
    func place(_ order: Order) async throws -> OrderID
}

/// Binance refinement: symbol-scoped cancellation.
protocol BinanceBroker: Broker {
    /// Cancels all open orders for one symbol.
    func cancelAll(symbol: String) async throws
}

/// Interactive Brokers refinement: real-time bars.
protocol IBBroker: Broker {
    /// Requests real-time bars for one contract.
    func reqRealTimeBars(symbol: String) async throws
}
```

`[实测]` This exact protocol-refinement shape typechecks under Swift 6.4.2
(`swiftc -typecheck`). It is refinement, not implementation inheritance:
differences stay in sub-protocols or concrete types.

**Hard boundary.** `Broker` must stay minimal. The moment Binance's `symbol`,
IB's `reqRealTimeBars` or any venue's auth fields are pushed into `Broker`,
the Gleam mistake has merely been re-written in Swift syntax. SDLTDD's gain
is not that Swift can express a bigger abstraction; it is that the AI can
express the *right-sized* one in a familiar form with a compiler-checked gap
list.

`associatedtype` keeps the contract generic. Call sites should use generic
constraints (`func route<B: Broker>(...)`) or a small concrete wrapper. Do not
erase everything to `any Broker` merely to avoid writing the constraint:
members using associated types are not callable through that existential
without explicit type erasure.

### 3. Conformance is the gap list

A missing requirement is reported by the compiler directly:

```swift
struct BinanceRESTBroker: BinanceBroker {
    typealias Order = String
    typealias OrderID = String
    // compiler: "type 'BinanceRESTBroker' does not conform to protocol
    //            'Broker'" / "candidate has non-matching type ..."
}
```

No clippy-style `todo` lint is needed. Each conformance error is one design
gap to review, not a warning class to wave through.

### 4. Mocks are conformances

A fake is another conformer, not a hand-written copy of the real type's API:

```swift
struct FixedClock: ClockProviding {
    let now: Date
}
```

The protocol decides what a test may substitute. If a test needs a seam the
protocol does not provide, change the protocol deliberately and review the
three questions — do not reach into the concrete type.

### 5. Pure data stays data

Do not invent protocols for `enum CountdownText`, `struct DataBar` or value
objects with no substitutable behaviour. Swift structs and enums are already
first-class; protocolise only boundaries with side effects, time, IO, window
management or a real test seam. `init` is idiomatic Swift — the GDLTDD
`new`/`create`/`make` ban does **not** transfer. Still do not invent a birth
function merely to feed an invented field.

## Swift-native guardrails

- **`@MainActor`** for AppKit/UI-bound types: the compiler, not a comment,
  enforces the thread model. A domain type stays actor-free and headless.
- **`actor`** only when real concurrent mutation exists; for a single main
  run-loop timer, `@MainActor` is lighter.
- **`Sendable`** on values crossing concurrency boundaries; do not paper over
  races with `@unchecked Sendable`.
- **`weak` / `unowned`** when a closure would otherwise retain its owner
  (timers, callbacks). This is a language rule, not a style preference.
- **Access control is part of the design.** `public` with no consumer produces
  no diagnostic (the same `pub` hole as GDLTDD); `internal` unused does warn.
  Ask who uses it instead of widening access.
- **`#if DEBUG` / `assert`** for compile-time-only checks and fixtures, never
  for production behaviour.
- **Swift Testing / `swift test`** for headless assertions; keep the domain
  target free of AppKit so it builds without a window server.

## The SDLTDD order

1. **Source.** Name the design document or owner quote. Copy the exact wording
   into `///` before writing any declaration.
2. **Protocol tree.** Write the smallest protocols that cover the real
   consumers. Add sub-protocol refinements only where a venue/backend really
   differs. No bodies.
3. **Three questions.** For each protocol, requirement and eventual conformer:
   what / who / why. Delete anything without a consumer or a citation.
4. **Gate.** Run `swift build -Xswiftc -warnings-as-errors` (or
   `swiftc -typecheck -warnings-as-errors` on the headless file set). Read
   every conformance error and warning to its line.
5. **Walk backwards.** Follow imports from this module to the top-level type;
   add missing contracts as documented skeletons too, then re-gate.
6. **Shape tests.** Bind conformers to explicit generic signatures, e.g.
   `func requireBroker<B: Broker>(_: B.Type) {}` then
   `requireBroker(BinanceRESTBroker.self)`. Record RED.
7. **Fill one requirement.** Implement one body in one concrete conformer;
   re-gate and re-run tests. Repeat to GREEN.
8. **Review the tree again.** Wording/citation drift survives a green build;
   only re-reading against the design finds it.

## Auditing an existing Swift project

Ask, in order:

- Is there a documented protocol where the design says there is a boundary?
- Is the base protocol minimal, with venue-specific requirements refined
  into sub-protocols and concrete types per venue?
- Are tests binding explicit signatures, or only asserting after the fact?
- Does domain code import AppKit/SwiftUI or read `Date()`/`Timer` directly?
- Are warnings silenced with `_`, `@unchecked Sendable`, or widened access?
- Does every `public` declaration have a real consumer?
- Were `fatalError("todo: …")` stubs left where a protocol would have been a
  better skeleton? If so, redesign the boundary rather than polishing the
  stub.

## Retired from the old draft

The earlier file mixed GDLTDD rules with EyePet-specific details and an
unhelpful "Swift has no clippy" framing. It is superseded by this one:
protocol-first prototyping, protocol refinement for real differences, and
compiler-enforced boundaries are the Swift-native way to carry DLTDD forward.

*Canonical file: `/Users/jk/gits/gl-center/knowledge/swift-document-led-tdd.SKILL.md`.*
*GDLTDD canonical: `/Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`.*
