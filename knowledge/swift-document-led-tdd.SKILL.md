---
name: swift-document-led-tdd
description: This skill should be used when building, reworking, or auditing a Swift module whose design must be settled before any working body exists — documented protocols as the skeleton, compiler conformance errors as the gap list, shape tests, then one body at a time. Trigger on Swift 文档领先的TDD / 先写协议和空架子 / 把设计搞对 / Swift protocol-first design, or whenever bodies, tests or protocol hierarchies are written before the type relations are fixed, or when asked to check whether a Swift project followed document-led TDD. For a Gleam project use gleam-document-led-tdd instead; for a Rust project use rust-document-led-tdd instead.
agent_created: true
---

# Swift document-led TDD (SDLTDD)

Settle the design in **documented protocols** before writing a working body. A
protocol tree with every requirement in place IS the design; a body written
before it is a guess.

The Swift-native skeleton is a **protocol**, not a half-written struct with
`fatalError("todo: …")`. Swift's compiler already reports what a type does not
implement, so the gap list is free and exact.

Method source: `gleam-document-led-tdd` (GDLTDD), canonical at
`/Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`.
Canonical for this port: `/Users/jk/gits/gl-center/knowledge/swift-document-led-tdd.SKILL.md`
(hard links: `~/.workbuddy/skills/swift-document-led-tdd/SKILL.md`,
`tools_ib/sib/.workbuddy/skills/swift-document-led-tdd/SKILL.md`,
`tools_ib/sib/docs/SDLTDD.md`,
`tools_ai/yourPetLovesYourEyes/docs/SWIFT-GDLTDD.md`). Edit in place only.

## The order

1. **Source.** Name the design document or owner quote. Copy the owner's exact
   wording into `///` before writing any declaration.
2. **Contract tree.** Write the smallest protocols that cover the real
   consumers. Sub-protocols only where a backend/venue really differs. No
   bodies, no conformers yet.
3. **Three questions** on every protocol, requirement and planned conformer
   (below). Delete anything without a consumer or a citation.
4. **Empty conformers.** Write one conformer per protocol with **no members**.
   The compiler now enumerates every unimplemented requirement — that list is
   the unimplemented list. Read each diagnostic to its line.
5. **Gate.** `swift build -Xswiftc -warnings-as-errors` (or
   `swiftc -typecheck -warnings-as-errors` over the domain file set). Never
   classify a class of diagnostics as "expected skeleton shape".
6. **Walk the imports backwards.** Add missing or wrongly-owned upstream
   contracts as documented protocols too, then re-gate until clean.
7. **Shape tests.** Bind the conformer to an explicit signature (see below).
   Record RED.
8. **Fill one requirement at a time.** Compile, re-run the gate, repeat to
   GREEN. The gate is fixed and runs from the first skeleton onward, in CI.
9. **Review the tree again** against the owner's design. Wording and citation
   drift survive a green build.

## Protocol-first prototyping

### The three shapes

```swift
// 1. Contract — no bodies, no storage.
/// Market-data boundary shared by every venue.
protocol QuoteProviding {
    /// Latest quote for one symbol.
    func quote(symbol: String) async throws -> Quote
}

// 2. Refinement — only the requirements that genuinely differ.
/// Binance-specific quote access.
protocol BinanceQuoteProviding: QuoteProviding {
    /// Order-book depth snapshot for one symbol.
    func depth(symbol: String) async throws -> Depth
}

// 3. Concrete — one type per real implementation.
struct BinanceRESTQuoteProvider: BinanceQuoteProviding { /* members filled later */ }
```

### Rules for the tree

- **A protocol earns its place** only when it has two or more real
  implementations (or a test double) **and** it marks a boundary with side
  effects, IO, time, or a substitutable behaviour. Pure data stays a
  `struct` / `enum` — do not protocolise `CountdownText` or `DataBar`.
- **Keep the base protocol minimal.** Every member must be implementable by
  every conformer without a "not supported here" branch. If one venue needs
  different data, that requirement belongs in a sub-protocol, not in the base.
- **Refine, never widen.** Venue-specific requirements go into sub-protocols
  (`protocol BinanceQuoteProviding: QuoteProviding`) or into the concrete
  type. Shared default behaviour goes in `extension QuoteProviding` as
  opt-in reuse — never as inherited storage that every venue must carry.
- **Prefer generics over existentials when the protocol has associated
  types.** `any P` cannot call members that mention them
  (`#ExistentialMemberAccess`); use `<B: P>` or `some P`.
- **One concrete type per implementation.** A single `struct Broker` that
  carries every venue's fields is the Gleam mistake re-written in Swift.

### The gap list is a compiler product

An empty conformer produces this (measured):

```
error: type 'A' does not conform to protocol 'P'
note: protocol requires function 'f(x:)' with type '(Int) -> ()'
note: candidate has non-matching type '(String) -> ()'
note: add stubs for conformance
```

That is the unimplemented list, per requirement, with exact signatures. No
`todo` lint is needed and none exists in Swift.

### Warnings are signals — but know which ones exist

Measured on Swift 6.4.2: the compiler warns for **unused local bindings
only** (`#NoUsage`, e.g. `initialization of immutable value 'x' was never
used`). It does **not** warn for unused function parameters, unused stored
properties, unused `private` members, or unused `internal` declarations
(dead-code warnings were removed). Therefore:

- Do not wait for an "unused parameter" warning to tell you a parameter has
  no owner — it never comes. After the body exists, an unused parameter means
  the design is wrong: use it or delete it.
- Do not silence a real `#NoUsage` warning by renaming to `_`. Swift's own
  suggestion to use `_` applies to a genuinely unneeded local — delete it
  instead of hiding it.
- `public` with no consumer produces no diagnostic (the same hole GDLTDD has
  in Gleam's `pub`). The three questions are the only defence.

## The three questions (R47)

Ask of every protocol, requirement, conformer and field:

1. **What does it do?** One concrete sentence that translates into code.
2. **Who uses it?** A real consumer — not a type annotation, not the test
   that was written for it.
3. **Why does it exist?** A citation to the owner's verbatim words or the
   design document, not your own prose. A name that appears in a ruling is
   not thereby the owner's name.

**Trigger (this is the part that catches inventions):** after writing each
`///`, translate it into *who reads or writes which concrete value*. A
sentence that cannot be translated is fabrication. Leave things un-named and
empty until a real consumer exists.

## Reviewing the skeleton (R43)

The purpose is to turn a design that was only **recorded** into one that is
**carried out**. Review the tree repeatedly, **before** bodies exist:

- Is the wording exact against the source?
- Was anything invented that the design never said?
- Does every name have a real consumer?
- Is each protocol still minimal, or did a venue's fields leak into the base?

A green compiler does **not** check where names came from; only reading back
against the design finds that. **Precondition:** this works because the
design is already mature and the work is transcription of it — it is not a
method for inventing a design from scratch.

## Shape tests

Bind a conformer to an explicit signature so a signature drift becomes a
compile failure:

```swift
func requireBroker<B: Broker>(_: B.Type) {}
requireBroker(BinanceRESTBroker.self)

let placeShape: (BinanceRESTBroker) -> (String) async throws -> String =
    BinanceRESTBroker.place
```

Record RED, then fill one requirement, re-gate, repeat to GREEN.

## Swift-specific guardrails

- **`@MainActor`** for AppKit/UI-bound types — the compiler enforces the
  thread model (`#ActorIsolatedCall` when a `actor` touches a main-actor
  method). Domain code stays actor-free and headless.
- **`actor`** only when real concurrent mutation exists; a single main
  run-loop timer is lighter as `@MainActor`.
- **`Sendable`** on values crossing isolation boundaries. Do not silence a
  race with `@unchecked Sendable`.
- **`weak` / `unowned`** when a closure would otherwise retain its owner
  (timers, callbacks).
- **No `Date()` / `Timer` in domain code** — inject a clock protocol, so the
  domain stays testable without a window server.
- **`#if DEBUG` / `assert`** for compile-time-only checks and fixtures, never
  for production behaviour.
- **`init` is idiomatic Swift** — the GDLTDD `new` / `create` / `make` ban
  does **not** transfer. Keep the intent: a birth function that cannot say
  WHICH birth it is, and that exists only to feed an invented field, is still
  a bug.

## What does not transfer from GDLTDD

| GDLTDD rule | Swift |
| --- | --- |
| `todo as "…"` bodies + compiler todo warning | no equivalent; the gap list is the **conformance error** |
| `todo`/`Unimplemented function` diagnostics | absent — use empty conformers |
| unused-function-argument warning | absent in Swift — unused parameters are silent |
| `////` module doc | `///` doc comments + a module header comment |
| `new` / `create` / `make` ban | does not transfer; `init` is idiomatic |
| `gleam_dltdd` audit tool | none — use the checklist below |
| one type per module | protocols + one concrete type per implementation |

## Gates

```bash
# Type-check the whole package with warnings fatal (the fixed gate).
swift build -Xswiftc -warnings-as-errors
swift test

# Headless domain-only gate (no AppKit in the file set).
swiftc -typecheck -warnings-as-errors Sources/Domain/*.swift

# Style gate. Plain `swift format lint` exits 0 on findings — use --strict.
swift format lint --strict --recursive Sources Tests
swift format format --in-place --recursive Sources Tests
```

`swift format` ships with the toolchain (swift-format 6.4.4 here); no
third-party install is needed. Inside a sandboxed agent host, `swift build`
may fail with `sandbox-exec: sandbox_apply: Operation not permitted` — add
`--disable-sandbox`; that is a host restriction, not a Swift rule.

## Audit checklist

For an existing Swift project, ask in order:

- Is there a documented protocol where the design says there is a boundary?
- Is every base protocol minimal, with backend differences in refinements or
  concrete types?
- Does any single concrete type carry several backends' fields?
- Are tests binding explicit signatures, or only asserting after the fact?
- Does domain code import AppKit/SwiftUI, or read `Date()` / `Timer` directly?
- Are warnings silenced with `_`, `@unchecked Sendable`, or widened access?
- Does every `public` declaration have a real consumer?
- Do leftover `fatalError("todo: …")` stubs remain where a protocol would
  have been the better skeleton? Redesign the boundary instead of polishing
  the stub.

## Measured on this machine

Toolchain: Apple Swift 6.4.2 (swift-driver 1.168.6), swift-format 6.4.4,
Xcode 27.2 SDK, arm64.

| fact | how it was measured |
| --- | --- |
| missing conformance → `error: type 'A' does not conform to protocol 'P'` + per-requirement notes | `swiftc -typecheck` |
| signature mismatch → `note: candidate has non-matching type '(String) -> ()'` | `swiftc -typecheck` |
| `any P` cannot call members using associated types (`#ExistentialMemberAccess`) | `swiftc -typecheck` |
| unused **local** binding warns (`#NoUsage`); unused parameter / property / `private` member / `internal` decl do **not** | `swiftc -typecheck`, whole-module `swift build` |
| `-warnings-as-errors` turns that warning into `error:` and fails the build | `swift build -Xswiftc -warnings-as-errors` |
| `swift format lint` exits 0 on findings; `--strict` exits 1 | `swift format lint [--strict]` |
| `actor` → `@MainActor` call is an error (`#ActorIsolatedCall`) | `swiftc -swift-version 6 -typecheck` |
| global mutable `var` is main-actor isolated in Swift 6 | `swiftc -swift-version 6 -typecheck` |
| `swift build` needs `--disable-sandbox` on this host | manifest compile failure |
