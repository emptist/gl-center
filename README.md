# gl-center — the Gleam knowledge centre under `gits/`

Owner rulings 2026-11-13, verbatim:

> "不要链接目录结构，仅去硬link gleam-thinking-core 那个文件，因为各自的项目中有几个版本，造成混乱必须设计这个单一数据源"
>
> "skill等等文档也一样处理，放在哪里，谁用谁链接就行了，单一文件链接，说link的时候，在unix世界就是指单独文件的"
>
> "这样在我的 gits/里面就有了一个gleam语言的skill等等资料中心。各project不用去各自为政，混乱不堪"

---

## Owner standing rules for AI developers（2026-11-26）

> owner 2026-11-26 给出的 6 条长期要求，按原话要点落盘。第 3 条原文 `sill` 是
> `skill` 的打字错误。前面 2026-11-13 的三条逐字裁定与本节不冲突：前者定义
> "一个文件、一个硬链接"的协议，本节定义 AI 应遵循的工作规则。
> 第 7 条是 owner 2026-11-29 追加的。

1. **用户新项目将会恪守 Gleam+BEAM，是 30 年编程实践的最终选择。**
   glibe 已记录的逐字是"我用了几十年时间，从Smalltalk出发，归宿到BEAM，
   以后不会再变化了"（`tools_ib/glibe/README.md:43-45`、
   `tools_ib/glibe/docs/RULINGS.md:5757`）；本条按 owner 本次表述写作 30 年。
   新项目默认 BEAM-native、Gleam 优先，不再另起技术路线。

2. **AI 编程要想高效率获得成功，需要不断学习总结 Gleam 语言和 BEAM 的相关知识技能。**
   本中心的存在理由就是把 AI 本机实测与 owner 裁决集中到可硬链接的单一文件；
   §0 的"官方文档优先 + 自己实测 + 矛盾两边都读都测"是学习方法，
   §4b 的"新知识追加到 canonical 文件"是总结落盘方式。
   `knowledge/think-in-types.md:7-8` 记着 owner 逐字："你还必须要有skill之类的东西，约束你的思维模式。"

3. **AI 要牢记 PDCA，并且有两个 skill 直接相关：plan 阶段在前，要用到 plan 那个 skill；
   DCA 在后，要用到 GDLTDD 那个 skill。这两个 skills 要经常维护。**
   plan skill = `planning-and-task-breakdown`（owner 2026-11-26 明确点名：`~/.workbuddy/skills/planning-and-task-breakdown/SKILL.md:2`
   与 `~/.config/opencode/skills/planning-and-task-breakdown/SKILL.md:2` 同名）；
   DCA skill = `gleam-document-led-tdd`
   （§2 "The gdltdd skill, shared 2026-11-19"，`~/.workbuddy/skills/gleam-document-led-tdd/SKILL.md`）。
   历史注记（避免旧记录造成二次混乱）：`create-plans` 是另一个层级计划 skill，产出 `.planning/` 的
   BRIEF/ROADMAP/PLAN 结构（`tools_ib/glib/.workbuddy/memory/2026-09-20.md:75-76`），旧记录曾把两者并称
   "planning skill"（`tools_ib/glib/.workbuddy/memory/2026-10-04.md:232`、`2026-10-06.md:786-788`）；
   我之前把 `create-plans` 当成 owner 点名的 plan skill 是按产出格式倒推的，不是 owner 原话 —— 以本条
   owner 2026-11-26 裁定为准：plan skill 的名字是 `planning-and-task-breakdown`。
   GDLTDD 的 owner 原话与 DCA 六步见 `tools_ib/glibe/.planning/GDLTDD.md:1-8,15-25`。
   两个 skill 有新经验就追加到它们的 canonical 文件（§2/§5 的 in-place 规则），
   不另造平行版本。

   **P 阶段两个 plan skill 的对照表、选用意见、DCA 的 GDLTDD skill 文档 URL，
   一律见 `AI-GLEAM-BEAM-WORKFLOW.md`（本仓库根目录，与 README 平级）；此处不复述。**
   该文件是"AI Gleam+BEAM 编程项目工作流"总纲（PDCA 全流程），按 §4 文件级硬链接到
   `~/.workbuddy/skills/gl-center/references/` 与各项目 `docs/`；跨会话 URL 见该文件 §5/§6。

4. **gl-center 中的文档（files）凡是用到的，都一一采用硬连接（HARD link）方式，
   link 到自己项目的 docs 里面，一处改处处改，非常方便更新维护。**
   这就是开篇三条逐字裁定与 §2、§4b、§5 的单一文件协议：`ln` 不带 `-s`，
   只用文件级硬链接；编辑必须 in place；`stat -f '%i %l'` 验证同一 inode 与链接数；
   禁目录链接、禁 symlink。

5. **try_plushie 是 plushie 相关技术的实验室，不是其他实验室**；它专门用来试验
   plushie 相关各种技术、探索最佳方式，供其他项目采纳；其他项目应该充分学习，尽量采纳。
   **owner 2026-11-26 追加更正（逐字）**："try_plushie 是plushie相关技术的实验室，
   不是其他实验室。你写的漏掉了试验对象。"
   这个 plushie 相关技术实验室的定位见 `knowledge/plushie-cross-platform-measured.md:6-15`
   与 `tools_ib/try_plushie/README.md:3-7`、`plushie-architecture.md:42-55`。
   采纳范围遵守实验室自己的红线：学 plushie 各项能力、配套库对比与选择结果；
   交易/分析部分的 design/logic 是测试题材，不借鉴。
   **owner 2026-11-26 再次确认这是正确边界，并给出原因（逐字）**："只学 plushie
   能力/库选型、不学交易分析，这是对的，正确的边界，因为try_plushie 虽然我命名很明确，
   我的话也很明确，要学习的是plushie，但是AI还是会误解，所以必须给他定死。"
   因此这是**硬边界，不是建议**：即使项目名称已经写明 plushie、即使 owner 已多次说
   "要学习的是 plushie"，也不得据此把交易/分析部分纳入学习、借鉴或移植范围，
   更不得把它当成"泛技术实验室"来采纳无关试验。

6. **如果 AIs 在学习采纳 try_plushie 过程中发现了有待改进的地方，应该在它的项目 docs 内
   写 issues 报告、改进意见；在可以保证 try_plushie 代码质量不下降的前提下，
   可以着手对它进行改正，改正必须遵循以上 PDCA。**
   "它的项目 docs" 指 `tools_ib/try_plushie/docs/`；先 file:line 证据报告 issue，
   再按 P（create-plans）→ DCA（GDLTDD）走 RED→GREEN 与六门禁。
   同构授权已有先例：owner 对 `bar_stream_chart` 的原话见
   `tools_ib/glibe/.workbuddy/memory/2026-11-23.md:127-139`；
   glibe 2026-11-26 对 try_plushie 的 issue 报告写在 glibe 侧
   （`docs/ISSUE-2026-11-26-gui-rewrite.md`），尚不是对 try_plushie 代码的改动授权。

7. **AI 不会追踪变更历史——除非那一刻正被要求去追；所以共享文件必须在"当下"自足。**
   业主原话（2026-11-29，逐字）：*"as long as it is HARD linked to needed places,
   there are no problem for now. AIs are not good at tracing changes, unless at
   the moment they are required to do so, since they are designed to have no
   real memory."*
   这条解释了第 4 条为什么必须是**硬链接**而不是副本：硬链接只有一个 inode，
   AI 读到的永远是**当前**版本，它不需要知道"这文件改过没有"；副本则各说各话。
   **操作后果（三条）**：
   - 共享文件里不许出现"见上一轮 / 见 git log / 如前所述"这类**需要追溯才能读懂**
     的句子。写文件的人必须把**事实本身**写进文件。例：gdltdd skill 末尾的
     "Citation status, checked 2026-11-29" 对照表，把"路径已漂移"变成当下可读的
     事实，而不是留给下一个读者去查历史。
   - `.workbuddy/memory/YYYY-MM-DD.md` 是**草稿**，不是事实来源。跨会话要用的
     结论必须落进 canonical 文件（§2/§4b/§5 的 in-place 追加）。
   - 新写一个 skill 或文档时，**读者只有这一个文件**：文件必须自带来源、日期、
     实测环境，以及"哪些结论还没测"。rdltdd skill 照这条写：开头就写明
     "port of GDLTDD" 与 "measured on rustc 1.95.0"，结尾留
     "To be filled in as development reaches them"。

---

## 0. ⚠️ 文档来源声明

本仓库**所有文档均由 AI 制作**（Gleam 知识整理、BEAM 实测、项目间对比——
AI 负责写，owner 负责裁决是否纳入）。使用时必须：

1. **先读官方文档**再信这里的结论。官方永远是第一来源：
   - Gleam: https://gleam.run/documentation/
   - Erlang/BEAM: https://www.erlang.org/doc/
2. **自己实测**——"measured" 后缀的文档是在本机测得的，换机器、换 OTP/Gleam
   版本、换 OS 就可能不同。
3. 遇到矛盾，**两边都读、都测**——不要盲目取信，也不要盲目否定。
4. 本仓库的价值在于：把 AI 在本机实测过的坑、结论、owner 裁决集中在
   一个可硬链接的地方，省得每个项目各写各的。结论可以复用，数字不能。

---

This repository is that centre. It is a real Gleam package, a flat shelf of
single-file hard links, and ONE canonical thinking-core file. Projects do not
keep their own copies any more; whoever needs a file links to it.

## 1. One file, one link — the thinking core

`gleam-thinking-core.md` at the root of this repo is the single source. These
four names are **one file**, not four versions (same inode, same bytes):

| Name | Role |
|---|---|
| `/Users/jk/gits/gl-center/gleam-thinking-core.md` | canonical name in the centre |
| `~/.workbuddy/skills/gl-center/references/gleam-core.md` | the skill's authoritative copy |
| `tools_ib/glibe/docs/gleam-thinking-core-to-memory.md` | glibe's git-tracked mirror |
| `prog_langs/.../speak_engl/docs/gleam-thinking-core.md` | speak_engl's former stale copy |

Measured 2026-11-13: all four are inode `337552766`, `22713` bytes, `cmp`
identical. The stale 325-line `speak_engl` variant (R21 / R49 violations) and
the enriched "standard" are no longer live content — both are preserved under
`variants/`. `COMPARISON.md` still records the line-level decisions, including
the two general Erlang-interop gotchas that the enriched version had added to
§8.

The inode number and link count ARE the relation, so `stat` is the check.
`cmp` is only a byte-level sanity check and is trivially true for two names
of one file:

```
stat -f '%i %l' /Users/jk/gits/gl-center/gleam-thinking-core.md \
  ~/.workbuddy/skills/gl-center/references/gleam-core.md \
  /Users/jk/gits/hub/tools_ib/glibe/docs/gleam-thinking-core-to-memory.md \
  /Users/jk/gits/hub/prog_langs/swift/two_way_com_training/speak_engl/docs/gleam-thinking-core.md
```

## 2. The flat shelf — `knowledge/`

`knowledge/` is **one level deep: 39 files on disk (29 tracked by git +
10 added 2026-12-07 and not yet committed), 0 subdirectories, 0
symlinks** (18 in the original shelf, plus `externals.md`,
`beam-doors-measured.md` and `beam-cross-platform-measured.md`, all added
2026-11-15, plus `gleam-document-led-tdd.SKILL.md`,
`beam-on-the-ground-measured.md` and `binance-api-measured.md`, all added
2026-11-19, plus `plushie-cross-platform-measured.md` and
`fabric-agent-runtime-measured.md` added 2026-11-21, plus
`rust-beam-nif-interop.md` added 2026-11-28,
`rust-document-led-tdd.SKILL.md` added 2026-11-29, plus
`swift-vs-gleam-for-ai-assisted-dev-measured.md`,
`hex-pm-connectivity-measured.md`, `gleam-lsp-in-workbuddy-measured.md`,
`value-update-semantics-measured.md`,
`workbuddy-agent-capabilities-measured.md`,
`gleam-beam-interop-case-study.md`, `etf-format-choice-measured.md`,
`git-commit-workflow.md` and `mob-framework-ecosystem.md` added
2026-12-07). Eachadded 2026-12-07). Each
file is a single `ln` to a single document in a WorkBuddy skill directory:
`SKILL.md`, sixteen `references/*.md`, and four `workflows/*.md` point into
`~/.workbuddy/skills/gl-center/`
(the core card itself is NOT duplicated here — it is the root file above);
`gleam-document-led-tdd.SKILL.md` and `rust-document-led-tdd.SKILL.md` are
whole single-file skills and point into
`~/.workbuddy/skills/gleam-document-led-tdd/` and
`~/.workbuddy/skills/rust-document-led-tdd/`. There is no mirrored
directory tree. A file is placed here once; whoever uses it links to it.
One exception, measured 2026-11-19: `beam-on-the-ground-measured.md` was
contributed by an AI that does not use WorkBuddy (owner: *"这个作者AI可能并未
使用workbuddy"*), so it has NO WorkBuddy counterpart. Its second name is a hard
link into the producing project's docs:
`prog_langs/.../audio_splitter/docs/beam-on-the-ground-measured.md` — same inode
`341770712`, links 2. That is still the same one-file protocol, just a different
consumer directory.

A second such contributed doc, added 2026-11-19: `binance-api-measured.md`
(first-party Binance kline-stream evidence), hard-linked into its producing
project at `tools_ib/try_plushie/docs/binance-api-measured.md` — same inode
`342160097`, links 2, no symlink. Like `beam-on-the-ground-measured.md` it has
no WorkBuddy counterpart; the project's `docs/` is its second name.

A third contributed doc, added 2026-11-21: `plushie-cross-platform-measured.md`
(plushie cross-platform capability measurements + companion-library selection
results, distilled from the `try_plushie` lab). Hard-linked into its producing
project at `tools_ib/try_plushie/docs/plushie-cross-platform-measured.md` — same
inode `342488015`, links 2, no symlink. No WorkBuddy counterpart; the project's
`docs/` is its second name. Note the lab's owner ruling recorded in that doc:
the trading/analysis part is a test subject, **not** something to learn from —
only the plushie capabilities and the library comparison/selection are.

A fourth contributed doc, added 2026-11-21: `fabric-agent-runtime-measured.md`
(install/compile/run measurement of the `fabric` 0.5.0 Gleam LLM-agent runtime).
Hard-linked into `tools_ib/try_plushie/docs/fabric-agent-runtime-measured.md` —
same inode `342623563`, links 2, no symlink. No WorkBuddy counterpart; the
project's `docs/` is its second name.

A fifth contributed doc, added 2026-11-21: `workbuddy-agent-capabilities-measured.md`
(what WorkBuddy itself directly/indirectly supports for agent, memory,
self-improvement and Gleam-programming-assistant work; first-party docs pages
plus local config/skill state, graded direct / indirect / not-equivalent).
Hard-linked into `tools_ib/try_plushie/docs/workbuddy-agent-capabilities-measured.md`
— same inode `342641338`, links 2, no symlink. Its verdict keeps the two
categories separate: WorkBuddy has these capabilities as an environment, but it
is not an embeddable Gleam dependency like Fabric.

A sixth contributed doc, added 2026-11-22, consolidated 2026-12-10:
`beam-plushie-concurrency-measured.md` (BEAM scheduler internals, ERL_AFLAGS
tuning +S/+SDcpu/+SDio, macOS 9 BindType measured all unbound, Linux-only
`+sct` prerequisite, four-project layout audit, and **§6 the single canonical
ruling on multi-App vs BEAM processes vs distributed nodes**, with verified
plushie / Elm / BEAM official quotes). Hard links: this canonical file,
`~/.workbuddy/skills/gl-center/references/`, plus `try_plushie/docs/` and
`glibe/docs/` since 2026-12-10 — same inode, no symlink. The earlier claim of
a `speak_engl` root link was stale; no such file exists.
核心决策之一：BEAM 调优放用户级 `~/.zshenv`，不碰项目代码——§5 待办 #1 已关闭。

A seventh contributed doc, added 2026-12-07: `swift-vs-gleam-for-ai-assisted-dev-measured.md`
(the owner's question *"if general business logic and framework design were done
in Swift, would it be easier for you and other AIs?"*, answered under the
owner's corrected premise — **Swift means giving up plushie**, since plushie
ships 6 SDK languages and **none is Swift**). Measured with commands
re-runnable from the doc: plushie's renderer is a **separate process speaking a
wire protocol over stdin/stdout** and the protocol core is language-neutral
(protocol 52 / encode 571 / decode 2065 / tree 1737 lines, zero BEAM deps), so
a Swift SDK is *architecturally tractable* — but **a three-angle global GitHub
search found no Swift binding at all** (official org, all-of-GitHub by
language, and by protocol identifier → 0 real hits), and the **diff lives in
the SDK**, not the renderer. **`tree.diff` → ID-keyed `PatchOp` has no SwiftUI
Charts counterpart** (`Chart` rebuilds its plot per body evaluation; the
primitive was rebuilt in ~20 lines of Swift to prove it is buildable but then
owned by the project). **SwiftUI Charts itself is stronger than the first round
claimed** — candlesticks (`RuleMark`+`BarMark`), crosshair hit-testing
(`chartOverlay`+`proxy.value(atX:)`) and O(1) auto-scaling (`chartYScale` +
incremental bounds) all **build and work**; the *rendering* requirements are
met, the *incremental-diff* one is not, and Swift has no web target while plushie
does. Swift's diagnostics are better, but its overload dumps are verbose; the
Gleam namespace footgun is real (`import gleam/dict` + bare `Dict` fails —
types do not enter the namespace on import, only functions do); the ecosystem
gap is ~200× (>100-star repos: Swift 8862 vs Gleam 46); and, correcting a
likely assumption, hand-written Erlang across `glib`/`glibe`/`try_plushie` is
essentially zero (the 126/885/283 `.erl` files are all vendored under
`build/`+`deps/`), with **0** `gleam/otp` and **0** `gen_server` references —
so the BEAM target is **not load-bearing**. Verdict: Swift is the better
language for AI-assisted **domain logic without a GUI**; for `try_plushie` it
is the wrong move because the GUI experiment *is* the subject.
Hard-linked into `tools_ib/try_plushie/docs/swift-vs-gleam-for-ai-assisted-dev-measured.md`
— same inode `347240194`, links 2, no symlink. No WorkBuddy counterpart; the
project's `docs/` is its second name.

**Round 2–4 additions to the same file (2026-12-07).** The owner followed up
three times and each was answered by measurement, not argument:

- *"you can search on github to see if anyone has done some swift for
  plushie"* → `[实测]` three-angle global search (official org,
  all-of-GitHub by language, by protocol identifier) → **0 real hits**; the
  official site lists six SDK languages and Swift is not among them.
- *"本地不方便做的尝试你可以通过github actions做"* → a Swift client was
  **built and runs**: `github.com/emptist/plushie-swift-probe`, **21/21
  probe checks + 15/15 unit tests, green on `ubuntu-latest` and
  `macos-latest` CI**. It drives the real renderer over the wire protocol
  (handshake → snapshot → Swift-computed ID-keyed patch → read-back), and
  the renderer validates Swift's diff end to end. Two findings worth
  keeping: the renderer requires `update_props`/`replace_node` ops to
  appear **before** `insert_child` (a rule **absent** from the public
  wire-protocol reference), and CoreFoundation's `CFBooleanGetTypeID` is
  Apple-only — using it failed the Linux build outright.
- *"你可以不管跨平台，我们聚焦Apple平台"* → the cross-platform criterion
  is dropped, and §2d asks what survives. §2d.6 then found the answer is
  narrower than expected: **the headless test surface belongs to the
  renderer, not the SDK** — `[源码]` `plushie-renderer-lib/src/scripting.rs`
  implements the tree queries, selector resolution, event synthesis and
  canvas hit-testing, and the SDK's `testing/renderer.gleam` only sends
  three message types (`query`, `interact`, `tree_hash`). `[实测]` Proved
  from Swift with **no plushie SDK in the project**: find-by-id,
  find-by-text, a synthesised click through the real widget path, and the
  canonical tree hash — 30/30 probe checks, green on Linux and macOS CI.
  So the case for staying on plushie reduces to "its widget layer and
  app runtime are already written" — an *avoided-effort* argument, not a
  *capability* one. §5 was rewritten accordingly, and §2e adds the
  `bar-stream-chart-swift` port (our own chart core in Swift, 33 tests
  green, AppKit/CoreGraphics host, macOS-only CI).

> **Link caveat, measured 2026-12-07.** Editing this file through the editor
> **broke the hard link** — the editor's atomic save replaced the `gl-center`> directory entry, leaving two independent inodes (`347240194` and `347238666`),
> both with `links 1`. This is exactly the failure mode recorded in §5. Repair:
> `cp <new> <other>.new && mv <other>.new <other> && ln -f <centre> <other>`,
> then verify with `stat -f '%i %l'` (not `cmp` — `cmp` cannot tell a copy from a
> link) **after every edit** to a shared document, not only at creation time.

An eighth contributed doc, added 2026-12-07: `hex-pm-connectivity-measured.md`
(the owner's *"hex.pm 似乎遭遇了某种 block，太荒唐了"* → characterisation of the
block). Verdict: **there is no block** — 36/36 API probes, the tarball host,
and a full reproduction of the original failing scenario (fresh `gleam new`
project, no manifest, `gleam check`) all succeed, the last in 1.8s. Two
mechanisms worth keeping: (a) the shell environment injects a local proxy
`127.0.0.1:58749` and **the gleam binary honours `HTTP_PROXY`/`HTTPS_PROXY`/
`NO_PROXY`** (verified in the binary's string table), so a hex.pm problem
inside gleam may be a *proxy* problem; `gleam` has no `--proxy` flag, so the
env vars are the only lever; (b) a blank `dig +short repo.hex.pm` is a
**measurement trap** — that host is behind Fastly and resolves correctly
(`CNAME n.sni.global.fastly.net`), the blank output was an answer-formatting
artefact, not a DNS block. The original failure is reported as
**non-reproducible** rather than reverse-engineered into a confident story.
Hard-linked into `tools_ib/try_plushie/docs/hex-pm-connectivity-measured.md`
— same inode `347239079`, links 2, no symlink.


A tenth contributed doc, added 2026-12-07: `value-update-semantics-measured.md`
(the owner's observation that **Gleam cannot update a field — it always
needs a new value — while a Swift `struct` with `var` updates in place**,
so `glibe`'s "compute indicators into an intermediate state, then load
into `DataBar`" design would be unnecessary and the code much simpler).
**Corrected by the owner 2026-12-08**: the framing "Gleam cannot update a
field" was quoted as a **weakness**; it is a **feature** — *"that is
feature but not bug, since BEAM is for distributed computing. It is the
strength of Gleam but not its weakness."* Immutability is what makes BEAM
concurrency lock-free, race-free and cheap to copy; the owner's own ruling
archive says so (`glibe/docs/RULINGS.md:1015`, `:5763`, `:5757`). The doc
now opens with a §0 carrying that correction and reframes itself as a
**fit statement**, not a defect list: the cost is real for a single-process
pipeline, the benefit is real for a distributed one. The measurement itself
stands: `[实测]` `glibe`'s `DataBar` is a 26-field record and `compute_bar` performs **8 record
copies per bar**; on BEAM a record update copies the whole 26-word
tuple, so that is **208 words of copying + GC pressure per bar**, and
the isolated measurement is **27–31×** (20k and 200k samples, stable and
linear). `[源码]` The reason `glibe` needs an intermediate container at
all is language-imposed: Gleam's `Dict` admits only one value type, so
per-indicator states must share a fixed-shape tuple that each indicator
then interprets selectively. `[推断]` In Swift the whole layer
disappears — mutate the struct, no intermediate dict, no final assembly,
and per-indicator states become real Swift types instead of shared
slots. `[实测]` The honest boundary is kept: 27–31× is Gleam's isolated
upper bound and **no equivalent Swift-side timing has been run yet**;
the zero-copy claim is inferred from the language semantics.
Hard-linked into `tools_ib/try_plushie/docs/value-update-semantics-measured.md`
— same inode `347274647`, links 2, no symlink. The affected project is
`glibe`, not `try_plushie`.
A ninth contributed doc, added 2026-12-07: `gleam-lsp-in-workbuddy-measured.md`
(using Gleam's LSP to help an AI write correct Gleam). Three scope points the
owner insisted on are recorded up front: **`gleam lsp` is a subcommand of the
Gleam compiler binary itself — it is not fabric's, and the two subjects are
documented separately**; this file is about **driving LSP from WorkBuddy**,
where the LSP is an agent-callable tool returning structured text, whereas in
VSCode/Neovim/Helix it serves a human at a screen and gives an agent nothing
readable — so the *invocation recipes are WorkBuddy-specific* and the §5 table
marks the other columns as configuration models, not measurements; and the
measured verdict that the **compiler** is the real safety net (skeleton stage
= 12 honest diagnostics, shrinking to 0 as bodies were filled; real RED before
GREEN; 8/8 tests green) while the **LSP** contributes navigation and inventory
(hover returning the `///` doc comment alongside the signature, symbol
inventory, cross-file references) and **cannot** propose what code *should* be.
Also records the measured Gleam AI trap: `import gleam/dict` then bare `Dict`
fails ("not defined or imported") because **types do not enter the namespace
on import — only functions do**; `dict.Dict(...)` is required.
Hard-linked into `tools_ib/try_plushie/docs/gleam-lsp-in-workbuddy-measured.md`
— same inode `347239116`, links 2, no symlink.

Measured 2026-11-15: `externals.md` had two **byte-identical but separate
inodes** (centre `339942506`, skill `339942149`, `cmp` 0). `cmp` cannot tell a
copy from a link; `stat -f '%i %l'` can. `ln -f` replaced the skill's loose
copy with a link to the centre's inode (now links 3: centre, skill reference,
and `tools_ib/glibe/docs/externals.md`, linked for easy reference). Editing
must be **in place** — an editor's atomic save replaces one directory entry
(§5). `beam-doors-measured.md` and `beam-cross-platform-measured.md` were added
the same way, each as a single-file hard link, with no `-s` anywhere.

```
ln /Users/jk/gits/gl-center/knowledge/type-reflex.md \
   <some-project>/docs/type-reflex.md
```

That is the whole protocol. No sync daemon, no copy step, no guard script.
Editing either name edits the same inode.

### The gdltdd skill, shared 2026-11-19

`gleam-document-led-tdd.SKILL.md` is the document-led-TDD skill (owner name
"gdltdd"). It is a **whole skill in one file** — valid SKILL.md frontmatter
plus body — so it needs no `references/` tree. Measured: centre
`knowledge/gleam-document-led-tdd.SKILL.md` and
`~/.workbuddy/skills/gleam-document-led-tdd/SKILL.md` are one inode
(`341913160`, links 2, `cmp` 0). The centre is canonical; the WorkBuddy skill
name was a loose copy (links 1) before it was replaced with `ln -f`.

A consumer either loads it in place from the centre path, or links it into its
own project — one file, the same protocol as §2:

```
ln /Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md \
   <project>/.workbuddy/skills/gleam-document-led-tdd/SKILL.md
```

Editing the shared file is **in place only** (§5): new experience and
enlightenments — e.g. the 2026-11-19 compound-todo refinement — were appended
to the skill body before the link was made, and a future append edits this same
inode. An editor's atomic save would replace the name and drop the link.

### The rdltdd skill, shared 2026-11-29

`rust-document-led-tdd.SKILL.md` is the **Rust port** of the gdltdd skill
(owner name "rdltdd"), created from the Gleam original plus the experience of
the 2026-11-28 Electron → plushie Rust rewrite
(`tools_ai/yourPetLovesYourEyes`). Same one-file protocol as the gdltdd skill
above, same in-place-only editing rule.

Measured: centre `knowledge/rust-document-led-tdd.SKILL.md` and
`~/.workbuddy/skills/rust-document-led-tdd/SKILL.md` are one inode
(`344954133`, links 2, `cmp` 0).

**Where the shared skills actually live** (checked 2026-11-29 by scanning the
whole home directory for the inode — `stat` link counts alone do not prove a
set is complete, because a name can be unreachable by `find`):

gdltdd — inode `341913160`, **7 names**, all present:

```
~/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md      (canonical)
~/.workbuddy/skills/gleam-document-led-tdd/SKILL.md
~/.trae/skills/gleam-document-led-tdd/SKILL.md
~/.trae/skills/gleam-document-led-tdd/gleam-document-led-tdd.SKILL.md
~/.trae/skills/gl-center/gleam-document-led-tdd.SKILL.md
~/.trae-cn/worktrees/gl-center/knowledge/gleam-document-led-tdd.SKILL.md
~/.trae-cn/worktrees/gl-center/gleam-document-led-tdd.SKILL.md
```

rdltdd — inode `344954133`, **3 names**, all present:

```
~/gits/gl-center/knowledge/rust-document-led-tdd.SKILL.md         (canonical)
~/.workbuddy/skills/rust-document-led-tdd/SKILL.md
~/gits/hub/tools_ai/yourPetLovesYourEyes/.workbuddy/skills/rust-document-led-tdd/SKILL.md
```

Owner ruling, 2026-11-29: *"perhaps, workbuddy is enough"*. The Rust skill is
therefore linked into **WorkBuddy only** — the WorkBuddy skill root plus the
one Rust project that needs it. The Trae / Trae-CN mirrors were created first
and then removed; the Gleam skill keeps its Trae names because they predate
the ruling and other AIs already read them.

What the port keeps: the order (doc → skeleton → compiler gap list →
walk-backwards → RED → fill one body → GREEN) and the carried rulings — the
three questions (R47), warnings-are-not-expected (R48), the skeleton review
(R43).

What the port drops, on purpose: the **`new` / `create` / `make` ban (R49)**
— `new` is idiomatic in Rust — plus the Gleam-only syntax and commands
(`todo as "…"`, `////`, `gleam build --warnings-as-errors`,
`gleam export package-interface`, `gleam_dltdd`).

What the port adds, measured on rustc 1.95.0 / clippy 0.1.95:

- **`todo!()` is silent.** rustc reports nothing and `clippy::todo` sits in
  the `restriction` group at default level `allow`. Only
  `-W clippy::todo` makes it visible, and `-D warnings` then makes it
  `error: todo should not be present in production code` (exit 101).
  **The Rust skeleton gate must carry `-W clippy::todo`** or the
  "unimplemented list" is empty.
- `#![warn(missing_docs)]` is a compiler-checked gate for "every type, field
  and function carries a `///`" (rustc's own level for `missing-docs` is
  `allow`, so the attribute is what turns it on).
- `unused variable: x` (warn by default) is the Rust echo of Gleam's *Unused
  function argument* — the warning that exposed the AI-invented type in the
  GDLTDD story. Do not silence it with `_x`.
- The **`pub` hole is the same hole Gleam had**: a `pub fn` nobody calls
  produces no diagnostic in a lib or a bin crate; `dead_code` fires only for
  non-`pub` items.

The two skills cross-link: the gdltdd skill's header points at the Rust port,
and the Rust port lists the dropped and added rules against their Gleam
counterparts.

### The sdltdd skill, shared 2026-12-08

`swift-document-led-tdd.SKILL.md` is the **Swift port** (owner name "SDLTDD"),
promoted from the draft in `tools_ai/yourPetLovesYourEyes/docs/SWIFT-GDLTDD.md`.
Its load-bearing idea: in Swift, POP protocol refinement lets an AI write
`protocol Broker` + `protocol BinanceBroker: Broker` / `protocol IBBroker:
Broker` without collapsing every venue into one big abstraction. That is why
SDLTDD is more practical than Gleam DLTDD for an OOP-trained author. The
Gleam ruling still stands — in Gleam, create a standalone type per broker, no
`Broker` module.

Canonical: `knowledge/swift-document-led-tdd.SKILL.md`, hard-linked into
`tools_ai/yourPetLovesYourEyes/docs/SWIFT-GDLTDD.md`,
`tools_ib/sib/docs/SDLTDD.md`,
`~/.workbuddy/skills/swift-document-led-tdd/SKILL.md` and
`tools_ib/sib/.workbuddy/skills/swift-document-led-tdd/SKILL.md` — one inode
(`347444408`, links 5), no symlink. In-place-only editing applies, as with
gdltdd and rdltdd.

The third draft was **rewritten from scratch** after review (owner: *"the
SDLTDD.md is not like a SKILL at all, it's like a plot of a research report
and it may contain errors"*). The rewrite is a real skill: front matter with
trigger conditions, the order, the three questions (R47), the skeleton review
(R43), shape tests, Swift-specific guardrails, gates, an audit checklist, and
a "what does not transfer from GDLTDD" table. The research-report furniture
(lineage sections, evidence-grade markers, retired-draft notes) is gone.

Two claims from the earlier drafts were **measured false** and are now
corrected in the skill (Apple Swift 6.4.2, swift-format 6.4.4):

- **"unused parameter warns"** — Swift does **not** warn for unused function
  parameters, unused stored properties, unused `private` members or unused
  `internal` declarations; only unused *local* bindings warn (`#NoUsage`).
  The Rust/Gleam "unused argument" signal does not transfer, so the skill
  states it explicitly and leans on conformance errors instead.
- **`swift format` is not third-party** — it ships in the toolchain
  (`swift format lint --strict --recursive`; plain `lint` exits 0 on
  findings, `--strict` exits 1).


## 3. The Gleam package — where the design note lives

`gleam.toml` (`name = "gleam_language"`, `target = "erlang"`),
`src/gleam_language.gleam` and `test/gleam_language_test.gleam`. The `////`
module documentation of `src/gleam_language.gleam` is the
virtual-design / entity-development note: the two shapes, the stage order,
the "find the missing link" method, the one-type-one-module division of work,
why a type carries the fact, why a stream is not a list, what the compiler
checks in each stage, and the three-shape layer probe. It quotes the owner
verbatim and cites glibe's `RULINGS.md` only as provenance.

`gleam docs build` renders it to HTML; `gleam export package-interface`
emits all 103 documentation lines plus the `///` text of `Stage`, its two
constructors and `to_string` into `package-interface.json` — the compiler's
own anti-drift check on the knowledge, not a prose promise.

## 4. How another Gleam project references this centre

In the consuming project's `gleam.toml`:

```toml
[dependencies]
gleam_language = { path = "../../../gl-center" }   # from glibe
# or: { path = "/Users/jk/gits/gl-center" }
```

```gleam
import gleam_language.{type Stage, Entity, Virtual}
```

Measured 2026-11-13 in a throwaway consumer: both the relative and the
absolute `path` form resolve, compile and import with 0 errors, and
`gleam build --warnings-as-errors` is green. One caveat measured the same
day: a consumer's own `gleam docs build` does **not** render a dependency's
`////` text. The documentation is produced by THIS package in THIS
directory — export it here, or read `knowledge/` directly.

For non-Gleam consumers (a project that only wants the card), use the
single-file hard link in §2 instead; a path dependency carries code, not
markdown.

## 4b. How an AI consumes this centre — with and without WorkBuddy

The same files serve two kinds of consumer. Both follow §2/§5; only the
discovery and the link destination differ. Everything below is verified on this
machine (2026-11-19).

### WorkBuddy AI (skills auto-discovered from `~/.workbuddy/skills/`)

1. Already installed: `~/.workbuddy/skills/gl-center/SKILL.md` (the thinking
   core, hard link, inode `324709842`) and its `references/`, `workflows/`.
   Just load the `gl-center` skill by name — no linking needed to read.
   `gleam-document-led-tdd/SKILL.md` is likewise installed as a hard link
   (inode `341913160`), and `rust-document-led-tdd/SKILL.md` the same way
   (inode `344954133`) — the Rust port of the same method.
2. To use a shelf file inside a *different* WorkBuddy project, link it into that
   project's own skill dir (§2 example). The project can then load it as a skill.
3. New knowledge goes in by appending to the canonical file **in place** —
   `cat >>`, `>`, `cp src name`, or an editor that writes the file in place.
   **Do not use Python** (owner 2026-11-23: *"禁止在任何情况下使用Python！
   只会干扰，没有任何可取之处。"*), and do NOT edit a
   linked file through an editor that does write-temp-then-rename (atomic save):
   that replaces the name with a fresh inode and silently drops every other
   link (§5). After any edit: `stat -f '%i %l' <both names>` must still show one
   inode and the same link count.

### Non-WorkBuddy AI (plain file access, no skill loader)

1. No skill registry is needed — the centre is a plain directory of markdown.
   Read the files directly:
   - thinking core: `/Users/jk/gits/gl-center/gleam-thinking-core.md`
   - the shelf: `/Users/jk/gits/gl-center/knowledge/*.md`
   - the gdltdd skill as a normal doc:
     `/Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`
   - the rdltdd skill (the Rust port) as a normal doc:
     `/Users/jk/gits/gl-center/knowledge/rust-document-led-tdd.SKILL.md`
   - the Gleam design note: `src/gleam_language.gleam` `////` block (§3), or
     `gleam docs build` / `gleam export package-interface` output.
2. To keep a local name in your own project, hard-link the single file (§2):
   ```
   ln /Users/jk/gits/gl-center/knowledge/<file>.md <project>/docs/<file>.md
   ```
   — or, if the project has no `docs/`, put it beside its `README.md`. This is
   exactly how `beam-on-the-ground-measured.md` was linked into
   `audio_splitter/docs/`.
3. To depend on the *code* (the `Stage` types / `////` note), use the `gleam.toml`
   path dependency in §4 — links carry markdown/code files, a path dependency
   compiles the package.
4. Same rules as WorkBuddy for editing: in-place writes only, no symlinks
   (`ln -s` is ruled out), no directory links. `find <dir> -type l` must be empty.

### What does NOT travel to GitHub

A hard link is a filesystem fact, not git data. When the centre is pushed to
GitHub, the remote stores ordinary file bytes; a consumer who clones gets an
independent copy with **no link back** to the centre (§5, "git clone" row).
The link exists only on this machine between the local paths. Both audiences
must re-create it locally (`ln`) after a fresh clone; reading the markdown from
the clone works without any link.

## 5. A hard link cannot break; a directory entry can be replaced

Owner 2026-11-13, verbatim:

> "file link (ln without -s or anything else) should not be broken in a
> unix/linux filesystem. since it is basically a record of pointers to
> actual storage on disk filesystem, if it is so easy to break, then it is
> not linked."

That is the exact model: the inode owns the storage and counts its
directory entries; `ln` adds one more name pointing at that inode. There is
no reference chain and nothing that can dangle — only a symbolic link can
dangle. What earlier notes called a "broken link" was **one name being
replaced by a new, independent file**.

Measured 2026-11-13 on this machine (APFS device `16777231`):

| Action | What the filesystem does |
|---|---|
| `ln a/file.md b/file.md` | second directory entry for the SAME inode; link count 2 |
| edit in place, `> name`, `cp src name` over an existing link | writes THROUGH the existing inode; every name sees it, link count unchanged |
| `ln dir_a dir_b` | `EPERM` — Unix links are file-level, directories cannot be linked |
| `mv` / `rename(2)` **within one filesystem** — including renaming the directory that CONTAINS the file, or renaming the link name itself | moves a directory entry only; SAME inode, link count unchanged. Proven 2026-11-19 below |
| editor atomic save (write temp = NEW inode, `rename` over the name), `git checkout -- <file>`, `git restore` | the name ends up pointing at a fresh inode; the other names still hold the original file and the link count drops by one |
| `git clone` on another machine | git stores bytes, not directory entries — the clone gets ordinary independent files; the relation never travelled |
| another filesystem / volume | `ln` refused; hard links cannot cross devices |
| `ln -s a b`, then remove `a` | the ONLY dangling-link case, and it is a symlink |

Measured 2026-11-19 (`/tmp/gleam_rename_probe`, APFS): a file `dirA/file.md`
hard-linked to `outside_link.md` (inode `341919344`, links 2). `mv dirA dirB`
— renaming the **containing directory** — left the inode and link count
unchanged; then `mv outside_link.md renamed_link.md` — renaming the **link
name** — did too; writing through one name was visible through the other.
Owner 2026-11-19: *"file link will remain even I would change the folder name
the file now lives in … renaming should not break any hard link"* — this is
why the centre may be renamed for GitHub without any relinking. A rename is
not an inode replacement; only a fresh-inode overwrite is (row above).

So the single source is a filesystem fact, not a protocol: no `cmp` gate,
no guard script, no sync daemon, nothing to re-copy. The only discipline is
HOW a name is written — write in place. `cp` over an existing hard link was
measured to keep the inode (`339900185`, link count 2 before and after), so
it is safe; earlier notes that listed it as a breaker were wrong.

If a name has been replaced, `stat -f '%i %l'` shows a link count short by
one. Re-add that one directory entry:

```
ln -f /Users/jk/gits/gl-center/gleam-thinking-core.md \
  /Users/jk/gits/hub/tools_ib/glibe/docs/gleam-thinking-core-to-memory.md
```

`find <dir> -type l` returning nothing is the check that no symlink slipped
in. The owner explicitly ruled out symbolic links.

## 6. History, kept but not live

- `variants/glibe__docs__gleam-thinking-core-to-memory.md` — the B version,
  now the single source.
- `variants/speak_engl__docs__gleam-thinking-core.md` — the stale A version.
- `variants/standard__pre-convergence-2026-11-13.md` — the enriched
  "B + two §8 gotchas" standard that this repo used to declare canonical.
- `variants/PROVENANCE.md`, `variants/diffs/`, `COMPARISON.md` — provenance
  and line-level evidence.

These are deliberately independent files, NOT links: a historical snapshot
must not change when the live card does. The earlier README's section
"Migration status — NOT applied (by owner decision)" is superseded by the
2026-11-13 rulings quoted at the top of this file.

The `GIT MIRROR` paragraph in `knowledge/SKILL.md` (line 44) still describes
the older copy-and-`cmp` protocol and says *"This skill copy is the source of
truth"*. It is a stale DESCRIPTION, not a hazard: `cp` over an existing hard
link keeps the inode, and `cmp` is trivially true for two names of one file.
Rewriting the skill's loading protocol is left for the owner.

## 7. Gates (2026-11-13)

```
gleam check                              -> 0
gleam test                               -> 0
gleam format --check src test            -> 0
gleam docs build                         -> 0
gleam export package-interface           -> 0
gleam build --warnings-as-errors         -> 0   (no warnings)
```

## 8. Boundaries

No symlinks. No mirrored directory tree. No guard script, no sync daemon, no
automatic cross-repo write. No business implementation — the `////` note is
the design-stage artifact; `to_string` is the only computed value in the
package.

## 9. Official Gleam URLs — the source, when gl-center is not enough

Only gleam.run and packages.gleam.run are reliable. No third-party books,
tutorials, or cheatsheets.

https://gleam.run/documentation/
https://packages.gleam.run/

hex.pm is where BEAM packages live (Gleam, Elixir, Erlang, any BEAM language).
Gleam uses hex.pm as its package registry — gleam run → packages.gleam.run is
the official index, hex.pm is the underlying host:

https://hex.pm/

gleam.run has no sitemap and is hard to search. When you need to find
something fast across Gleam packages, use deepwiki (has site-level search):

https://deepwiki.com/gleam-lang/

gl-center says **what works here** (measured on this machine, this Gleam
version). gleam.run says **what the language intends** (may change). When
the two disagree — read both. The counterexample in gl-center is compiled;
the convention in gleam.run is guidance.
