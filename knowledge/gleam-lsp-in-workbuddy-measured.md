# Using Gleam's LSP inside WorkBuddy — measured 2026-12-07

> **Read this first: three scope clarifications the owner insisted on.**
>
> 1. **This is Gleam's own LSP, not fabric's.** `gleam lsp` is a subcommand of the **Gleam
>    compiler binary itself** (verified below). It has nothing to do with the `fabric` package.
>    The two are unrelated subjects and are documented separately:
>    `fabric-agent-runtime-measured.md` is about fabric; **this file is not**.
> 2. **This file is about using LSP *in WorkBuddy*.** The LSP protocol is a standard, but
>    *how you drive it* is tool-specific. VSCode, Neovim, Helix and WorkBuddy each reach the
>    same server through a different client with different ergonomics. See §5.
> 3. **The question being answered**: *"can WorkBuddy help you write correct Gleam, using the
>    right language?"* — measured, including the parts where the answer is **no**.

---

## 1. What was actually measured

The owner asked: *"你需要用正确的 gleam 语言，看他能不能智能化地帮助你书写正确的 gleam"*
("use the correct Gleam language; see whether it can intelligently help you write correct Gleam").

Method: take a design that was **already decided by the owner** — an O(1) streaming variance
recurrence (Welford), which is the correct answer to the O(n²) batch-recompute problem this
workspace bans — and write it from scratch using the `gleam-document-led-tdd` (gdltdd) method,
recording at each step **which capability actually helped**: the compiler, the LSP, the skill,
or me.

### The subject module

`src/running.gleam` in `~/gits/hub/test_fabric` (a throwaway probe project):

```gleam
pub type RunningStats {
  RunningStats(count: Int, mean: Float, m2: Float)
}

pub fn empty() -> RunningStats
pub fn push(stats: RunningStats, sample: Float) -> RunningStats
pub fn count(stats: RunningStats) -> Int
pub fn mean(stats: RunningStats) -> Float
pub fn variance(stats: RunningStats) -> Float
```

---

## 2. The four assistance layers, separated by who actually did the work

This is the core of the measurement. The honest breakdown:

| layer | what it gave | would a bare LLM have got it? |
|---|---|---|
| **Gleam compiler** | 12 diagnostics at the skeleton stage: 1 unused import, 1 unused private constructor, 5 `todo`, 5 unused argument. Each with file, line, caret and a fix hint | **no** — it caught every "I declared but never implemented" case and would have caught type errors later |
| **`gleam format --check`** | caught 2 unformatted files *after* everything was green | **no** — a model writes valid-but-unformatted Gleam constantly |
| **gdltdd skill** | the *order* of work: docs → typed skeleton → empty shape test → real assertions → fill bodies one at a time | **no** — this is the method, not the language |
| **WorkBuddy LSP** | type info, symbol inventory, cross-file references for a file I had just written | **partly** — a strong model may infer these, but it cannot *guarantee* them |

### 2.1 Compiler as the design probe — measured

At the skeleton stage (docs + types + `todo` bodies, zero working code):

```
gleam build --warnings-as-errors
  → 12 diagnostics
  → error: 0
```

The compiler acted as an **executable checklist of what is not yet implemented**. Every
diagnostic was a true statement about missing work — no false positives, no noise.

### 2.2 RED before GREEN — measured, and this is the part a model skips

Filling bodies one at a time, the diagnostic count shrank **12 → 10 → … → 0**, and each
shrink was attributable to exactly one completed function.

The assertion tests were written *before* the bodies, against the `todo` implementations:

```
3 failures, each carrying file:line and the todo text
```

That is a real TDD RED state, captured — not asserted from memory.

### 2.3 Final state — measured

```
gleam build --warnings-as-errors   → clean
gleam format --check src test      → clean (after formatting 2 files)
gleam test                         → 8 passed
```

---

## 3. The LSP measurement (WorkBuddy-specific)

### 3.1 Setup — what is actually installed

`~/.workbuddy/plugins/local/gleam-lsp/.lsp.json`:

```json
{
  "lspServers": {
    "gleam": {
      "command": "/opt/homebrew/bin/gleam",
      "args": ["lsp"],
      "extensionToLanguage": { ".gleam": "gleam" }
    }
  }
}
```

`[实测]` **`gleam lsp` is a subcommand of the Gleam compiler binary itself**:

```
$ gleam lsp --help
Run the language server, to be used by editors
Usage: gleam lsp
```

**This is the ownership point**: the language server ships with the compiler. It is not a
third-party plugin, not part of fabric, and not something this project maintains. WorkBuddy's
plugin file merely *points at the same binary* with the `lsp` argument — which is exactly what
an editor's LSP client does.

### 3.2 What the WorkBuddy LSP tool returned (measured)

Driving the server through WorkBuddy's LSP tool against the file I had just written:

| operation | result |
|---|---|
| `hover` | returned the signature **and the `///` doc comment** |
| `documentSymbol` | full symbol inventory with signatures |
| `findReferences` | 5 references across `src/` and `test/` |
| `workspaceSymbol` | (exercised; result not recorded in this session) |

**The `hover` result including the doc comment is the interesting one.** It means the LSP gives
back *the documentation as written*, so a doc-led workflow can be verified: if `///` says one
thing and the signature says another, the LSP shows both side by side.

### 3.3 Where the LSP did **not** help — honest

- It is a **read** tool. It reports what the code *is*; it does not propose what it *should be*.
  Design decisions were still mine/the owner's.
- It gave **no help with the compile errors themselves** — that is the compiler's job, and the
  compiler's diagnostics were better for that purpose (they point at the exact expression with
  a caret and a concrete fix hint).
- **It was not needed for the type errors**, because `gleam build` already reports those with
  better locality. Its unique value was *navigation and inventory* (hover, symbols, references).

---

## 4. The honest verdict: does WorkBuddy + LSP make AI write better Gleam?

**Yes, but the credit splits three ways, and the language is the biggest part.**

1. **The compiler is the real safety net** — not the LSP. Type errors, unused code, non-exhaustive
   patterns, formatting: all caught mechanically, every time. *Measured*: 12 → 0 diagnostics,
   8/8 tests green.
2. **The LSP adds navigation and inventory**, which a model can otherwise only guess at.
   *Measured*: hover/doc-comment, symbol inventory, cross-file references.
3. **The method (gdltdd) is what prevents "looks done but isn't"** — the failure mode this
   workspace cares about most.

**And the language itself is a real asset for AI authoring**, for two measured reasons:

- `[实测]` **Diagnostics are precise and actionable.** A deliberately broken Swift probe showed
  what "good" looks like; Gleam's equivalents point at file, line and a caret:
  ```
  error: Unknown module
     ┌─ src/x.gleam:8:20
     │
   8 │     [k, v] -> case int.parse(v) {
     │                    ^^^
  No module has been found with the name `int`.
  ```
- `[实测]` **But Gleam has a genuine AI trap** — see §6.

---

## 5. ⚠️ This is WorkBuddy-specific — other tools differ

**The LSP protocol is standard; the client is not.** The same `gleam lsp` server behaves
differently depending on what drives it:

| aspect | **WorkBuddy (measured here)** | VSCode | Neovim | Helix |
|---|---|---|---|---|
| how the server is launched | plugin `.lsp.json` → `command: gleam`, `args: ["lsp"]` | extension auto-discovers `gleam lsp`; needs no config file | `vim.lsp.start('gleam')` or `cmd = {"gleam", "lsp"}` in `lspconfig` | `language-servers = ["gleam"]` in `languages.toml` |
| how an agent invokes it | **an LSP tool with `operation` + `filePath` + `line`/`character`** — the agent calls it as a tool, and it runs **on demand, in this session** | a human moves the cursor; there is no agent-callable API | via `vim.lsp.buf.*` functions, scripted by Lua | keyboard-driven, `goto_definition` etc. |
| whether the server auto-starts | only when the agent calls the tool | on file open | on demand / `LspStart` | on buffer focus |
| diagnostics surface | returned as tool output | as red squiggles in the editor | as virtual text / floating window | as diagnostics in the status line |
| what the agent gets | **structured text** (symbol lists, references, hover text) — usable in reasoning | nothing an agent can read | nothing an agent can read | nothing an agent can read |
| refactors / code actions | **not measured** — not exercised | ⌘. quick fixes, rename | `vim.lsp.buf.code_action` | not built in |

**The load-bearing difference**: in a normal editor, the LSP serves *a human looking at a
screen*. In WorkBuddy, the LSP is **a tool the agent calls**, and its output comes back as
**text the agent can reason over**. That is why it counts as "AI assistance" here and would
not, in the same way, in VSCode.

**Consequently**: the recipes in this file (`hover` on a file path + line + character, etc.) are
**WorkBuddy recipes**. The underlying facts about Gleam (what `hover` returns, that symbols are
inventoried) are portable; the *invocation* is not.

---

## 6. ⚠️ The Gleam namespace footgun — measured, and worth knowing before you write Gleam

This bit me during the measurement, and it will bite any model trained mostly on Rust/TS/Elixir:

```gleam
import gleam/dict

pub fn f() -> Dict(String, Int) { todo }
```

```
error: Unknown type
  ┌─ src/d.gleam:2:22
  │
2 │ pub fn f() -> Dict(String, Int) {
  │                      ^^^
The type `Dict` is not defined or imported in this module.
```

**Measured behaviour**: `import gleam/dict` makes the module's **functions** available
unqualified, but **types stay qualified**. The failing code above is fixed by:

```gleam
pub fn f() -> dict.Dict(String, Int) { todo }   // ← passes
```

`[实测]` The bare `Dict` fails **identically with and without** the import, so this is not a
missing-import problem — it is the namespace rule.

**Why it matters for AI authoring**: the error message says "not defined or imported", which
does not obviously say "qualify the type". A model that has never been told this will hit it
repeatedly. **This belongs in any Gleam guidance written for AI authors** — it is now recorded
here and in `swift-vs-gleam-for-ai-assisted-dev-measured.md`.

---

## 7. Reproduction

```bash
export PATH="/opt/homebrew/bin:$PATH"

# the LSP server is the compiler's own subcommand
gleam lsp --help
cat ~/.workbuddy/plugins/local/gleam-lsp/.lsp.json

# the compiler is the checklist: skeleton stage reports every unimplemented piece
cd ~/gits/hub/test_fabric
gleam build --warnings-as-errors    # → todo / unused warnings with file:line

# formatting is a separate gate that a model fails regularly
gleam format --check src test

# the namespace footgun
printf 'import gleam/dict\npub fn f() -> Dict(String, Int) { todo }\n' > src/d.gleam
gleam build          # → error: Unknown type ... `Dict` is not defined or imported
printf 'import gleam/dict\npub fn f() -> dict.Dict(String, Int) { todo }\n' > src/d.gleam
gleam build          # → passes
rm src/d.gleam
```

**Note on the probe location**: the module was written in `~/gits/hub/test_fabric`, a
throwaway project, because a fresh `gleam new` project needs network access to resolve
`gleam_stdlib` + `gleeunit` (see `hex-pm-connectivity-measured.md` for what that looked like
when it stalled). The probe files (`src/running.gleam`, `test/running_shape_test.gleam`,
`test/running_assert_test.gleam`) are the measurement subject; they are not part of any
production project.

---

## 8. Scope note

- **Subject**: Gleam's LSP as driven **from WorkBuddy**, for the purpose of authoring correct
  Gleam. **Not** about fabric (see `fabric-agent-runtime-measured.md`), **not** about plushie.
- **Not measured**: `workspaceSymbol` output content; LSP code actions / refactors; LSP
  behaviour under concurrent edits; the same recipes in VSCode/Neovim (the comparison table in
  §5 is from their documented configuration models, not from running them here).
- The comparison table in §5 is marked as such deliberately: the WorkBuddy column is
  `[实测]`; the other columns describe **how those tools are configured**, not measurements
  taken in this session.
