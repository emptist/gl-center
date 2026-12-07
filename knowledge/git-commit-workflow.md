# Git Workflow — Mandatory Commit Rules

**Purpose:** Prevent accumulated uncommitted changes that grow into an
unreviewable blob. Small, frequent commits are non-negotiable.

---

## Rule 1 — Commit immediately after each logical unit

A commit MUST be created as soon as one of these is complete:

| Trigger | Example |
|---------|---------|
| A single bug fix | "Stop kills children" — done, test green → commit |
| A single feature | "voice ready gate" — done, test green → commit |
| A refactoring of one module | "push translate_status to Gleam coach_ui" → commit |
| A dependency upgrade | "audio_splitter 2.0.2 ETF migration" → commit |

**Maximum uncommitted scope:** one commit's worth. If you can't describe
the commit message in one line, you've already accumulated too much.

---

## Rule 2 — Pre-commit checklist (non-negotiable)

Every commit must pass ALL of these before `git commit`:

```bash
# 1. Build clean (warnings-as-errors)
gleam build --warnings-as-errors

# 2. Tests pass
cd platforms/desktop   && PLUSHIE_TEST_TIMEOUT=30000 gleam test
cd platforms/coach_spike && gleam test

# 3. Format check (never skip)
gleam format --check

# 4. LSP diagnostics clean (GetDiagnostics returns empty or only Hint)
```

If any fail, fix it. Do NOT commit broken code "we'll fix later."

---

## Rule 3 — One theme per commit

Each commit handles exactly ONE of:
- `fix`: a single bug or tightly related bugs
- `feat`: a single feature
- `refactor`: restructuring without behavior change
- `docs`: documentation changes only
- `chore`: build/config/rules

**NEVER** mix themes. Example of a BAD commit:
> "fix voice ready gate, migrate audio_splitter ETF, add drill_running guard,
> update docs"

Four unrelated things. Split into four commits.

---

## Rule 4 — Commit message format

```
type(scope): concise one-line summary

Optional body explaining WHY and key design decisions.
```

Types: `fix | feat | refactor | docs | chore | test | build`
Scopes: `domain | desktop | mobile | be(am) | platform | rules`

Bad: `fix bugs`, `update things`, `wip`
Good: `fix(desktop): voice capture ready gate — wait_ready before Listening`

---

## Rule 5 — Reject these anti-patterns

| Anti-pattern | Why it's bad |
|--------------|-------------|
| "Let me just finish this other thing first" | The pile keeps growing |
| "I'll commit before we push" | Push is never today |
| "It's just a small change" | Small changes multiply into unreviewable blobs |
| "WIP commits I'll squash later" | Squash loses incremental reasoning |
| Commit after merging 3 themes | Impossible to bisect regressions |

---

## Rule 6 — When in doubt, commit

If you're hesitating about whether to commit now or wait — commit now.
You can always make another commit 10 minutes later. Two focused commits
are infinitely better than one blob.
