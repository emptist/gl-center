# BEAM × plushie 并发模型 — 官方立标 + 四项目实证（2026-11-22）

Canonical name: `/Users/jk/gits/gl-center/knowledge/beam-plushie-concurrency-measured.md`

> **⚠️ Hard links (same inode; edits propagate)**: canonical = this file.
> Existing link: `~/.workbuddy/skills/gl-center/references/beam-plushie-concurrency-measured.md`.
> Since 2026-12-10 also linked into `try_plushie/docs/` and `glibe/docs/`
> (verify with `stat -f %i`). All links must stay on one filesystem.
> The earlier claim of a `speak_engl` root link was stale — no such file exists.

工具链实测：本机 OTP 29.1.2 / ERTS 17.1.1 / Gleam 1.19.2 / 8 逻辑核。
探针：`/tmp/erlflags_probe`（`gleam run`，exit 0）；`sample` 采样 `beam.smp` 与
`plushie-renderer-darwin-aarch64`；源码引用一律给 `文件:行号`。

---

## 0. 一句话结论

**plushie 没有 Elm 运行时。**「Elm」是架构范式名（Model/Update/View），不是
一个进程、不是一个运行时、不是第二套线程模型。plushie 只有**一个**渲染宿主：
Rust 写的 `plushie-renderer`（基于 iced fork），跑在**独立 OS 进程**里。

所以「plushie 多线程」这个问题被表述错了。真实的结构是：

```
BEAM 进程树（1 个 OS 进程，N 个 OS 线程）
  ├─ supervisor(RestForOne)          ← 每次 plushie.start 一个
  │   ├─ bridge actor                ← 持有 Erlang Port
  │   └─ runtime actor               ← MVU 事件循环（update/view/diff/patch）
  ├─ command.task / command.stream  → process.spawn 出的 BEAM 轻量进程
  └─ …

plushie-renderer（1 个独立 OS 进程，Rust + iced）
  ├─ tokio-rt-worker × 8            ← iced 的 async runtime
  ├─ plushie-writer × 1             ← 写 stdout 的专用线程
  └─ com.apple.NSEventThread × 1    ← macOS AppKit 事件线程
```

**两个 OS 进程、一次 `open_port`、一条 MessagePack 字节流。** 没有共享内存，
没有锁，没有 FFI 回调 BEAM。

> 证据：官方 SDK 列表为 Rust / Elixir / Gleam / Python / Ruby / TypeScript
> ——**无 Elm**（plushie-ui.com 首页 + docs.rs/crates/plushie）。
> 本地 SDK 包 `plushie_gleam 0.6.0` 里 `src/plushie/` 下有
> `runtime.gleam` / `runtime_web.gleam` / `bridge.gleam` / `bridge_web.gleam`
> —— `*_web` 是 **WASM 目标**，不是 Elm。

---

## 1. BEAM 官方并发模型（立标）

> **来源**：`https://www.erlang.org/doc/apps/erts/erl_cmd.html`（OTP 29 / ERTS 17.1.1）
> + `https://www.erlang.org/doc/apps/erts/erl_nif.html`。本地 OTP 版本确认：
> `erlang:system_info(otp_release)` = `"29"`，`system_version` 摘要
> `[smp:8:8] [ds:8:8:10]`（默认 8 普通 / 8 dirty CPU / 10 dirty I/O）。

### 1.1 三类调度器线程（官方原文 + 实测）

| 类型 | 旗标 | 默认创建数 | 默认在线数 | 上限 | 关键约束 |
|---|---|---|---|---|---|
| 普通调度器 | `+S Schedulers:SchedulerOnline` | 已配置逻辑处理器数（否则 1） | 已可用逻辑处理器数（否则 1） | 1024 | 可用负数做减法（`+S -2:-2` = 核数 -2）；0 重置；可运行时 `erlang:system_flag(schedulers_online, N)` |
| Dirty CPU | `+SDcpu DirtyCPUSchedulers:DirtyCPUSchedulersOnline` | = 普通调度器创建数 | = 普通调度器在线数 | 1024 | **不能超过**普通调度器数（官方原文：「避免 dirty CPU 活饿死普通活」） |
| Dirty I/O | `+SDio DirtyIOSchedulers` | **10** | — | 1024 | **不受 `+S` 限制**（官方明确：dirty I/O 只做 I/O bound 活，不抢 CPU） |

官方原文摘录（`erl_cmd.html`）：

> **`+SDio`**: "The amount of dirty IO schedulers is **not limited by the amount of
> normal schedulers** like the amount of dirty CPU schedulers. This since only I/O bound work is
> expected to execute on dirty I/O schedulers. If the user should schedule CPU bound jobs on dirty I/O
> schedulers, these jobs might starve ordinary jobs executing on ordinary schedulers."
>
> **`+S`**: "If the Erlang runtime system is able to determine the number of **logical processors
> configured** and **logical processors available**, Schedulers defaults to logical processors
> configured, and SchedulersOnline defaults to logical processors available; otherwise the default
> values are 1. If the emulator detects that it is subject to a **CPU quota**, the default value for
> SchedulersOnline will be limited accordingly."

百分比版：`+SP`（替代 `+S`）、`+SDPcpu`（替代 `+SDcpu`）。官方警告两者会交互
（8 核上 `+S 4:4 +SP 50:25` = 先 +S 设 4，再 +SP 用 50% of configured 覆盖）。

### 1.2 进程 vs 线程

BEAM 是**进程**模型：进程轻量、mailbox 收消息、值不可变、跨进程复制、不共享
内存。OS 线程（调度器）只是「跑进程的物理资源」。

`erl_nif.html` 原文：

> "Use this functionality with extreme care. [...] A native function that crashes
> will crash the whole VM. [...] A native function doing **lengthy work** before
> returning degrades responsiveness of the VM. [...] NIF 超过约 1ms 就该用
> dirty NIF，或 `enif_consume_timeslice` / `enif_schedule_nif` 让出。"

**这就是 BEAM 「多任务多线程」的正解**：多任务 = 进程；多线程 = 调度器线程池；
任务并行靠调度器数量，**不是**靠你自己造线程。

### 1.3 运行时调参（bind + 官方细节修正）

```erlang
% 运行时改在线 scheduler 数（不影响创建数）
erlang:system_flag(schedulers_online, N).
erlang:system_flag(dirty_cpu_schedulers_online, N).

% 查绑定状态
erlang:system_info(scheduler_bindings).
```

**⚠️ 重要修正**：本文 AI 初稿曾提到 `+sbwt`，**这个 flag 不存在**。官方只有：

| Flag | 不支持绑定时的行为 | 敢不敢用 |
|------|-------------------|---------|
| **`+sbt BindType`** | 打印错误 + **拒绝启动** | 只在确认平台支持时用 |
| **`+stbt BindType`** | 打印错误 + **静默退成 unbound** | ✅ 安全（macOS 上就是这个） |

官方原文（`erl_cmd.html`）：

> "The only difference between these two flags is how the following errors are handled:
> Binding of schedulers is **not supported on the specific platform**. No available CPU topology.
> If any of these errors occur when `+sbt` has been passed, the runtime system prints an error
> message, and **refuses to start**. If any of these errors occur when `+stbt` has been passed,
> the runtime system **silently ignores the error**, and start up using unbound schedulers."

**BindType 完整列表**（官方 `Valid BindType(s)`）：

| 值 | 含义 | 默认 |
|----|------|------|
| `u` | unbound — OS 决定线程跑哪个核、何时迁移 | ✅ |
| `ns` | no_spread | |
| `ts` | thread_spread | |
| `ps` | processor_spread | |
| `s` | spread | |
| `nnts` | no_node_thread_spread | |
| `nnps` | no_node_processor_spread | |
| `tnnps` | thread_no_node_processor_spread | |
| `db` | 默认；官方称 `thread_no_node_processor_spread` 是 `db` 的默认 | |

**BEAM 其他容易忽略的调度相关 flag**（官方原文）：

| Flag | 默认 | 说明 | speak_engl 相关性 |
|------|------|------|-----------------|
| `+scl true\|false` | **true** | scheduler compaction — 让尽可能少的 scheduler 满载跑，空闲 scheduler 让出 | GUI 单窗口场景可以关掉让负载均匀（speak_engl 只有一个 runtime actor） |
| `+sfwi Interval` | **0（禁用）** | scheduler-forced wakeup — 每 Interval ms 扫描 run queue，唤醒 sleeping scheduler | 官方说这是**长耗时 NIF 的临时 workaround**，未来会删。whisper NIF 如果 bump reductions 不好可能需要开 |
| `+IOs true\|false` | **true** | poll optimization — 把高频 fd 移到 scheduler 专用 pollset，降 CPU 但增单 fd 延迟 | ffmpeg port 的 stdin/stdout 是高频 fd，降延迟设 false |

### 1.4 官方 flag 传递路径（实测 + 官方文档）

**官方文档确认**（`https://www.erlang.org/doc/apps/erts/erl_cmd.html` OTP 29）：

> **ERL_AFLAGS** — "The content of this variable is added to the **beginning** of the command line for `erl`."
>
> **ERL_ZFLAGS** and **ERL_FLAGS** — "The content of these variables are added to the **end** of the command line for `erl`."

这三个是 `erl` 启动器自动读取的环境变量 —— **是官方推荐的 Emulator flag 传递方式**。
`A` = Anfang（German for beginning），`Z` = Ende（German for end），官方起名来自德语。

**Gleam 项目没有任何 `gleam.toml` 键能设 BEAM flag**（官方 toml 文档完整键列表：
`name` / `version` / `target` / `runtime` / `erlang.application_start_module` /
`erlang.extra_applications` —— 无 scheduler/vm/emulator flag 配置）。

**实测验证**：
```
# 环境变量生效
ERL_AFLAGS="+S 2:2 +SDcpu 1:1 +SDio 2" erl -noshell -eval '... system_info ...'
→ sched=2 dirty_cpu=1 dirty_io=2  ✅

# Gleam run 继承环境变量（底层调 erl 二进制）
ERL_AFLAGS="+S 2:2 +SDcpu 1:1 +SDio 2" gleam run -m desktop/plushie_coach_screen
→ 同样生效  ✅
```

**结论**：对 Gleam 项目，`export ERL_AFLAGS="..."` 启动前设置，就是官方推荐的
唯一项目级 BEAM flag 传递方式。不需要 shell alias 之外的任何 hack。
Erlang release 的 `rel/vm.args` 是 Mix/Rebar3 路径，Gleam 项目不用。

---

## 2. plushie 侧实测（源码 + 运行时采样）

### 2.1 BEAM 侧：一个 `plushie.start` = 一棵 OTP 树 + 一个 Port

`plushie_gleam/src/plushie.gleam:186-279`：

- `process.new_name("plushie.bridge")` + `process.new_name("plushie.runtime")`
  —— **每次 start 都生成新名字**（唯一的注册名，不是 `registered`）。
- `supervisor.new(Supervisor.RestForOne)`，两个 child：
  `bridge`（先起，开 Port）→ `runtime`（后起，进 MVU 循环）。
  `supervision.worker` + `restart(Transient)` + `significant(True)`。
- 返回 `Instance(supervisor: Pid, runtime: Subject(RuntimeMessage))`。

`plushie_gleam/src/plushie/bridge.gleam:446-462`：
`renderer_port.open_port_spawn(binary_path, args, env, options)` ——
**Erlang Port** 拉起 `plushie-renderer` 子进程，走 stdin/stdout。

`plushie_gleam/src/plushie/runtime.gleam:2334-2390`：
`command_encode.SpawnAsync/SpawnStream` → `process.spawn(fn() { ... })`
—— **每个 async/stream 是一个 BEAM 轻量进程**，用 `process.monitor` 跟踪，
结果用 `process.send(runtime_self, AsyncComplete(...))` 回投。

> 所以官方文档说「async tasks run in the host BEAM process, not inside the
> renderer binary」——它们是 **BEAM 进程**，不是 OS 线程，也不在 renderer 里。

### 2.2 Renderer 侧：Rust + iced，10 个 OS 线程

`sample` 实测（try_plushie 三 App 运行中，renderer pid 31540）：

```
8 tokio-rt-worker        ← iced 的 async runtime（iced 用 tokio）
1 plushie-writer         ← renderer 侧写 stdout 的专用线程
1 com.apple.NSEventThread ← macOS AppKit 事件线程
──────────────────────
10 线程
```

BEAM 侧同刻（`sample` pid 98850）：

```
8 erts_sched_    ← 普通调度器
8 erts_dcpus_    ← dirty CPU 调度器
10 erts_dios_    ← dirty I/O 调度器
1 erts_poll_ / erts_aux_ / erts_async_ / erts_ssig_disp / erts_smsg_disp
```

### 2.3 三 App 并行 = 三 renderer 子进程（实测）

`try_plushie/src/try_plushie.gleam:774-793`：`main` 调三次 `plushie.start`。

实测 `pgrep -fl "build/plushie/bin"` ⇒ **3 个 `plushie-renderer-darwin-aarch64`
子进程**，1 个 BEAM。日志里 `SOXLBUSDT REST 历史 500 根 · 已逐根 emit` 先于
`BTCUSDT` —— 两条流真并发。

> `[实测/非官方裁决]` 这是 try_plushie 自己跑出来的**形状**，不是官方文档推荐的
> 多窗口正解。官方正解见 §6.1/§6.2（一次 `start` + `view` 多 window）。

---

## 3. 两者如何配合、如何配置

### 3.1 配合机制（唯一一条路）

```
BEAM runtime actor ──port_command(MessagePack)──▶ renderer stdin
BEAM runtime actor ◀─────{port, {data, Bin}}────── renderer stdout
```

- **帧格式**：MessagePack 用 Erlang `{packet, 4}`（4 字节大端长度前缀）；
  JSONL 用 `{line, 65536}`。见 `bridge.gleam:34-37`。
- **背压**：Port 自带。写侧阻塞在 `port_command`（BEAM 会挂起该进程，不占
  调度器）；读侧进 mailbox。
- **崩溃隔离**：renderer 崩 ⇒ Port 关闭 ⇒ bridge 察觉 ⇒ **指数退避重启 Port**，
  bridge 进程本身不死（`bridge.gleam:1-6` 模块头原文）。
- **重启期间的语义**（官方 async-and-effects 章原文）：
  async task **继续跑**、结果照常送达、model 保留；
  **effect 被取消**，结果返回 `RendererRestarted`。

### 3.2 配置项在哪

| 层 | 配置 | 位置 |
|---|---|---|
| 调度器 | `+S` / `+SDcpu` / `+SDio` / `+SP` / `+sbt` | **`ERL_AFLAGS` 环境变量**（Gleam 无 toml 键） |
| 调度器（运行时） | `erlang:system_flag(schedulers_online, N)` | Gleam 里 `@external(erlang, "erlang", "system_flag")` |
| 进程优先级 | `erlang:process_flag(priority, high \| max \| low \| normal)` | 同上 |
| 绑定单个进程 | `erlang:spawn_opt(Fun, [{scheduler, N}])` | `@external` 调 `erlang:spawn_opt/2` |
| 传输模式 | `Spawn` / `Stdio` / `Iostream(adapter)` | `plushie.StartOpts.transport` |
| 多实例 | `plushie.start` × N，或 `StartOpts.session` | `plushie.gleam:186-279` |
| 脏 NIF | `#[rustler::nif(schedule = "DirtyCpu")]` | Rust 侧，跨语言不改 BEAM 配置 |

### 3.3 三个容易踩的坑

**坑 1：`+S 1:1` 不会自动把 dirty I/O 降到 1。** dirty I/O 默认 10，且不受
`+S` 限制。容器里要显式 `+S 1:1 +SDcpu 1:1 +SDio 1`。

**坑 2：不要在 BEAM 进程里做长阻塞调用。** 普通调度器给每个进程 timeslice，
NIF 期望 ≤1ms。speak_engl 的做法可作样板：whisper 的两个重 NIF 都标了
`schedule = "DirtyCpu"`（`whisper_cpp_native/src/lib.rs:332, 465`），
且回调里注明「fires on the dirty-CPU scheduler thread」故不能用
`OwnedEnv::send_and_clear`，改走专用 sender 线程。

**坑 3：三个 App = 三个 renderer = 三倍 GPU/内存。** 每个 renderer 自带
8 个 tokio worker + 自己的 wgpu surface。**但**如果只是想多窗口，官方
`plushie.start` 一次、view 返回多个 window 即可（`app-lifecycle.html`：
"view returns a list of top-level windows"），**不必**起 N 个 App。
try_plushie 起三 App 是因为要**三套独立的 MVU 循环**（§30 裁决），不是因为
多窗口。

**官方一手（2026-12-10 直读）**：plushie `composition-patterns.md` 逐字
"**All windows share the same model, `update`, and `view`. That's the whole
multi-window story; there is no separate window-manager state.**"；当前版
`shared-state.html` 逐字 "One app, many windows, real-time updates." 与
"Each connected renderer gets its own `plushie` runtime ... Each runtime is a
full Elm loop: its own subscriptions, event coalescing, error isolation."
⇒ 多 runtime 对应**多 renderer / 多客户端**，不是同进程多窗口。详见 §6。

---

## 4. 四项目实证审

### 4.1 try_plushie — ⚠️ 机制对、多窗口形状非官方正解（见 §6）

| 做法 | 位置 | 判定 |
|---|---|---|
| 三次 `plushie.start` = 三 runtime actor + 三 renderer | `src/try_plushie.gleam:774-793` | **实测有效，但不是官方多窗口正解**。旧引文「The right shape is N MVU loops, one per user」不在当前官方 guide 16（§6.3）；每次 start 确为新进程名 + 独立 RestForOne supervisor，进程级真并行属实。官方多窗口正解见 §6.1 |
| 每 App 一条 `command.stream` 喂自己的 chart | `src/try_plushie.gleam:191,200` | **对**。tag 唯一，无跨 App 路由 |
| WS 起在 `process.spawn` 的独立 BEAM 进程 | `src/live_feed.gleam:116` | **对**。官方 async-and-effects：async 在 host BEAM 跑，不在 renderer |
| REST poll 循环用 `process.sleep(5000)` | `src/live_feed.gleam:126` | **对**。`sleep` 是 receive 超时，不占调度器 |
| 窗口切换器用 `process.spawn` + 具名 Subject | `src/try_plushie.gleam:784` | **跨 App 时机制有效，但官方正解不需要它**：多窗口共享 model/update/view，"no separate window-manager state"（§6.1）；它是三 App 带来的自造补偿 |

**唯一的真问题**：poll 周期 **5000ms**（`src/config.gleam:53`）而 1m K 线
收盘间隔 60000ms —— 轮询频率是 K 线的 12 倍，12 次里有 11 次拉回同一根。
官方 law 16「频繁读取，有限采信」是**允许**的（emit 层有水位线挡住），
但成本上偏浪费。不是错，是可调。

### 4.2 speak_engl — ✅ 对，且是四家里最讲究的

| 做法 | 位置 | 判定 |
|---|---|---|
| 所有语音活都在 `command.task` 里跑，Actor 进程永不阻塞 | `platforms/desktop/src/desktop/plushie_coach_screen.gleam:47`（原文：「No voice command ever runs in the Actor process itself」） | **对**。官方：task 在 background process 跑，结果回投成 `Async` 事件 |
| whisper 重 NIF 标 `DirtyCpu` | `whisper_cpp_native/src/lib.rs:332,465` | **对**。官方 NIF 文档：>1ms 的 NIF 必须 dirty |
| ffmpeg 用 `open_port`，不是 NIF | `voice.gleam:563` | **对**。port 由 ERTS 驱动线程处理，不占调度器 |
| `spawn_unlinked` + `process.monitor` 管 capture 进程 | `voice.gleam:311` | **对**。unlinked + monitor 是 BEAM 标准父子模式 |
| 跨进程用 `Pid` 不用 `Subject`（Subject 有 owner 约束） | `voice.gleam:459`（原文：「Pid is the only safe cross-process handle — the Subject stays owned by」） | **对**。`gleam_erlang/process.gleam:247` 的 `receive` 要求 Subject owner |

**唯一可挑的**：桌面版 desktop 用 `command.task` 串行做「听 → 说 → 转写 →
评分」四段，每段一个 task，段与段之间靠 `AsyncEvent` 串起来。**这是对的**
（官方 GUI 章明确这么示范），但注意 `command.task` **同 tag 会取消上一个**——
`plushie_coach_screen` 用 `tts` / `stt` 两个不同 tag，正确。

### 4.3 glibe — ⏸ 还没到并发层，无从审

`src/glibe/app/runtime.gleam:78-80` 的 `update` 仍是
`todo as "06-05 C1/C2: ..."`。整个 `src/` **零** `plushie.start` /
`command.task` / `process.spawn`。

**但它的文档裁决方向是对的**（`docs/RULINGS.md:978-1030`，R31）：

> owner 原话：「gleam语言呀，是天然多线程，好像不需要actor那些东西…」
> 「并发单位是花园里每个活着的 `Timeframe`… BEAM 上让一个叶子活着只需
> `gleam/erlang/process.spawn` + 类型化 `process.Subject` + `process.receive`」

> ⚠ 引用里的「叶子」是**该项目自己的词汇**：`YinLeaf` / `YangLeaf`（`DataLeaf`
> 自定义类型，`glibe/src/glibe/leaf.gleam:49-53`），位于 `Timeframe` **之下**
> （模块依赖方向 `timeframe → branch → leaf`）。这段话里「并发单位」是
> `Timeframe`，而「让一个叶子活着」讲的是让 `YinLeaf`/`YangLeaf` 活起来。
> **本文档不使用「叶子」描述任何技术结构**——BEAM 侧一律叫 process / task
> process / actor。

这条与官方一致：Elixir Task / Gleam actor 都只是薄封装，官方
`gleam_otp/src/gleam/otp/actor.gleam:1-14` 自述 "An Actor is a process like
any other BEAM process"。

**一个需要提醒的事实**：`gleam/otp/task` 在 **gleam_otp v1.0.0-rc1 已被移除**
（本机 `build/packages/gleam_otp/src/gleam/otp/` 只有 `actor.gleam` /
`supervision.gleam` / `port.gleam` / `system.gleam` / `factory_supervisor.gleam`
/ `static_supervisor.gleam`，**无 task.gleam**）。历史 hexdocs 里的
`task.async` / `task.await` 是 0.16.x 的 API。现在要并发就用
`gleam/erlang/process.spawn` + Subject —— glibe R31 的裁决**恰好是当前唯一
正确的那条**。

### 4.4 bar_stream_chart — ✅ 对（它不该碰并发）

`gleam.toml` 依赖只有 `gleam_stdlib` + `gleeunit`。**零** plushie 依赖、零
进程、零线程。

它是一个纯函数库：`bar_stream_chart.gleam:8` 注释说 "into a backend (plushie
canvas in this project)" —— 它**产出**形状描述给 plushie 用，但自己不碰
运行时。这是正确的分层：**渲染并发是 plushie 的事，bar 计算是纯函数的事**。

---

## 5. 待办 / 风险

1. **~~speak_engl ERL_AFLAGS 项目级落点~~ — ✅ 已解决（用户级 `~/.zshenv`）。**
   2026-11-22 决策：BEAM 调优是**用户级偏好**不是项目级配置——
   任何 BEAM GUI 应用（Gleam plushie、Elixir、try_plushie、glibe）都
   能吃，放进 `~/.zshenv` 自动生效。项目代码里不放 Makefile、不放
   run.sh 包装、不改 gleam.toml，尊重 Gleam 的一体化设计。
   ```sh
   # ~/.zshenv — once per user, every zsh shell inherits it
   export ERL_AFLAGS="+S 4:4 +SDcpu 2:2 +SDio 4"
   ```
   验证：`erl -noshell -eval 'io:format("sched=~p cpu=~p io=~p~n",[...]), init:stop().'`
   → `sched=4 cpu=2 io=4`。
   已落地：`~/.zshenv` 修改 + speak_engl README / DEVELOPER_GUIDE 同步更新。
2. **speak_engl 绑定 flag — 实测结论：macOS 全不支持。**
   官方 `erl_cmd.html`：`+sbt` 不支持则拒绝启动；`+stbt` 不支持则静默退 unbound。
   本机 OTP 29 / ERTS 17.1.1 / macOS 8 核实测（2026-11-22）：
   ```
   +sbt db   → "setting scheduler bind type 'db' failed: not supported" → 拒绝启动
   +stbt db  → 启动成功，scheduler_bindings={unbound,unbound,unbound,unbound,unbound,unbound,unbound,unbound}
   +stbt {u,ns,ts,ps,s,nnts,nnps,tnnps,db} → 全部 9 种 BindType，8 slots 全 unbound
   默认（无 flag） → 同样 8 slots 全 unbound
   ```
   **结论：macOS 上 BEAM scheduler 绑定全白搭。** speak_engl 的 run.sh 不写任何
   bind flag（加了 `+stbt db` 也是静默 unbound，多花一次检测时间）。
   Linux 上可能有效（需要 `+sct` 指定 CPU topology 先），macOS 不用想。
3. **`+scl false`（禁用 scheduler compaction）试验。** 官方默认 `+scl true`
   让尽可能少的 scheduler 满载，适合 batch compute；但 GUI 单窗口可能想让
   load 均匀分散。speak_engl 只有 1 个 runtime actor + 几个 command.task，
   调度器永远不会真满载 —— `+scl` 对我们基本没影响，可以不动。
4. **`+sfwi`（scheduler-forced wakeup）暂不动。** 官方明确说是「长耗时 NIF
   不 bump reductions 的临时 workaround，未来会删」。whisper NIF 已标 DirtyCpu，
   且 Metal GPU 内部不占 BEAM 调度器。除非实测发现 scheduler 休眠导致 latency
   spike，否则不加。
5. **try_plushie 三 renderer 的 GPU 成本**未量化。三个 wgpu surface 同时在。
6. ~~**glibe 的并发裁决与 plushie 多 App 形状还没合流**~~ — ✅ 已合流（2026-12-10，§6）。
   结论：`Timeframe`/数据维度 = BEAM 进程层（必要时跨节点）；App = MVU/session 层，
   按 model 身份与窗口切分，**不按 broker × instrument × interval 组合数切**。
   glibe 单 App + publisher 进程、try_plushie 三 App 都归入 §6 的分层裁决。
   （`Timeframe` 之下还有 `YinLeaf`/`YangLeaf` 一层，那是 glib/glibe 自己的
   词汇，与本文档讨论的技术结构无关。）

---

## 6. 多 App / BEAM 进程 / 分布式节点：官方一手裁决与项目实证合流（2026-12-10）

> **为什么要集中在这里**：同一话题此前散落在
> `try_plushie/plushie-architecture.md` §30–31、
> `glibe/docs/ISSUE-2026-11-26-gui-rewrite.md` §1–2、
> `glibe/docs/RULINGS.md:5298-5310,5413-5419,6526-6535`、
> `glibe/docs/BEAM-RUNTIME-AND-RESOURCE-POLICY.md`。本节是**唯一知识点落点**，
> 项目文档只保留指针，不再各自重述。证据分级：`[官方]` = 一手 URL 直读；
> `[实测]` = 本机跑过；`[推断]` = 非官方结论，不得冒充官方。

### 6.1 官方原文（一手，逐字）

| 层 | 官方原文 | 来源 |
|---|---|---|
| Elm | "What happens within the Elm program though? It always breaks into three parts: **Model** — the state of your application / **View** — a way to turn your state into HTML / **Update** — a way to update your state based on messages." | `https://guide.elm-lang.org/architecture/` |
| plushie App | "`plushie.start(app, opts)` builds an OTP `rest_for_one` supervisor ... **Bridge** ... Opens the renderer port ... **Runtime** ... Owns the app model, runs the Elm loop, and talks to the bridge." | `https://hexdocs.pm/plushie_gleam/app-lifecycle.html` |
| plushie 多窗口 | "`view` returns a `List(Node)` of windows ... **All windows share the same model, `update`, and `view`. That's the whole multi-window story; there is no separate window-manager state.**" | plushie-gleam `docs/reference/composition-patterns.md`（raw GitHub 直读） |
| plushie 多 renderer | "make the authoritative model live in a single process, and let multiple renderers attach to it over the wire. **One app, many windows, real-time updates.**" / "**Each connected renderer gets its own `plushie` runtime** ... Each runtime is a full Elm loop: its own subscriptions, event coalescing, error isolation. The shared actor only holds the model and broadcasts." | `https://plushie-gleam.hexdocs.pm/shared-state.html` |
| plushie transport | `session` = "Session identifier for pooled / multiplexed renderers"；`Spawn` = "spawns the renderer as a child process via an Erlang Port"；`Iostream(adapter)` = "enables remote rendering: the Gleam app runs on one machine (server, cloud), the renderer runs on another" | `https://hexdocs.pm/plushie_gleam/configuration.html` |
| plushie 后台工作 | "`command.task` runs a function on a background process and delivers the return value as an event"；"Both tasks run in parallel"；"Async tasks run in the host BEAM process, not inside the renderer binary" | `https://hexdocs.pm/plushie_gleam/async-and-effects.html` |
| BEAM 并发 | "Erlang is designed for massive concurrency. Erlang processes are lightweight ... fast to create and terminate"；"A process is created by calling `spawn()`" | `https://www.erlang.org/doc/reference_manual/processes.html` |
| BEAM 分布式 | "A distributed Erlang system consists of a number of Erlang runtime systems ... called a *node*. Message passing between processes at different nodes ... transparent when pids are used"；"spawn_link(Node, Fun) - Creates a process at a remote node" | `https://www.erlang.org/doc/reference_manual/distributed.html` |
| BEAM Port | "The Erlang process creating a port is said to be the port owner ... All communication to and from the port must go through the port owner"；"The external program resides in another OS process"；`erlang:ports()` = "all ports on the current node" | `https://www.erlang.org/doc/reference_manual/ports.html` |

### 6.2 三问裁决

1. **多 App 是唯一选择吗？—— 否 `[官方]`**。并发单位是 BEAM 进程/远端进程（BEAM 两行）；plushie 自己给了 `command.task/stream`、多 renderer 多 runtime + shared actor、`session` 复用 renderer、Iostream 远端渲染四条不靠"同机多 App"的路。
2. **是最佳选择吗？—— 不是普适最佳 `[官方]`**。App 是一个 model + Elm loop，多窗口由 `view` 一次返回（前两行）；计算并行/分布属于 BEAM 进程和节点（BEAM 两行）。**分层才是正解**：计算 → BEAM 进程/节点；App → 按 model 身份/session 切；窗口 → window list；跨机 → transport。
3. **合理吗？—— try_plushie 的实测形状合理，但不是官方多窗口正解 `[实测]+[官方]`**。三次 start 的两流真并发是实测（§2.3）；官方正解是一次 start + 多 window（§6.1）。推广到多 broker × instrument × interval 时，按组合数起 App 没有官方依据，且与"所有窗口共享 model/update/view"相悖；组合维度应落在 BEAM 进程层。

### 6.3 引证纠错（必须保留）

`try_plushie/plushie-architecture.md:2179-2181` 把四句标为 "[官方 guides/16-shared-state.md 原文]"：
"Plushie's MVU loop is single-model by design..." / "The wrong shape is a single MVU loop that tries to serve N renderers." / "The right shape is N MVU loops, one per user." / "Each SDK session owns its own `App`, its own model copy, its own subscriptions, its own view diffing."
**当前官方 guide 16 全文无这四句**（2026-12-10 直读复核；`glibe/docs/RULINGS.md:5306-5310` 早有同结论）。方向碰巧对（多 renderer 要多 runtime），但**措辞不是官方原文，不再作为官方依据**。§4.1 旧判定已据此改写。

### 6.4 项目实证对照（只记形状，不再各自重述官方）

| 项目 | 形状 | 出处 |
|---|---|---|
| try_plushie | 3× `plushie.start` = 3 runtime + 3 renderer；2 条 `command.stream` 真并发；`window_switch` 是三 App 带来的补偿 | §2.3 / §4.1；`src/try_plushie.gleam:773-800` |
| glibe | 1× `plushie.start`；publisher 进程持 `Instance`，经 `command.task` + `dispatch_event` 注入；多图是同一 App 里的稳定 ID widget | `glibe/docs/RULINGS.md:5413-5416,6530`；`src/glibe.gleam` 生产恰好 1 处 `plushie.start` |
| speak_engl | 单 runtime actor；语音活全在 `command.task`，Actor 不阻塞 | §4.2；`platforms/desktop/src/desktop/plushie_coach_screen.gleam:47` |
| bar_stream_chart | 纯函数库，零 plushie / 零进程 | §4.4 |

### 6.5 可钉死的不变量（每条挂官方依据）

1. **App = MVU/session 单元，不是数据单元** —— plushie App Lifecycle + Elm Architecture。
2. **多窗口不增加 App 数** —— "All windows share the same model, `update`, and `view`"。
3. **数据 fan-out 用 BEAM 进程/task，不用 App** —— BEAM Processes + plushie Async and Effects。
4. **分布式计算用节点与远端 spawn/消息，不用多 renderer** —— Distributed Erlang。
5. **Spawn 的 renderer 是本地 Port 子进程；跨机渲染用 Iostream/Stdio，不是把 Port 分布出去** —— BEAM Ports + plushie Configuration。
6. **跨 App 共享走 shared actor + `dispatch_event`，不共享 model** —— plushie Shared State。
7. **资源克制是 owner 政策，不是官方限制** —— `glibe/docs/BEAM-RUNTIME-AND-RESOURCE-POLICY.md`（owner 逐字 + `[推断]`）。

### 6.6 SwiftUI `App` ≠ plushie `App`：同名异物（2026-12-10，`[官方]`）

> 起因：业主问 "what exactly is an app in a plushie world?"。答案只落这里，不另建知识点文档。

1. **SwiftUI `App` = 声明式入口类型**。Apple 逐字："A type that represents the structure and behavior of an app."；`@main` "provides the entry point into your app"，"The protocol provides a default implementation of `main()` that the system calls to launch your app"，"You can have exactly one entry point among all of your app's files."。`body: some Scene`；`Scene` = "a part of an app's user interface with a life cycle managed by the system"。
2. **plushie `App(model, msg)` = callback 值，不是入口**。"`plushie/app.App(model, msg)` is an opaque record bundling all callbacks"（init / update / view / subscribe / settings / window_config / on_renderer_exit）。它自己不运行；`plushie.start(app, opts)` 才 "builds an OTP `rest_for_one` supervisor"（Bridge + Runtime + DevServer）并返回 `Instance(model)`。没有 "one entry point" 约束：shared-state 一页里多次 `plushie.start`，"Each connected renderer gets its own `plushie` runtime"，每个 runtime "a full Elm loop: its own subscriptions, event coalescing, error isolation"。
3. **窗口状态语义相反** —— 最能证明两者不是同一概念。SwiftUI `WindowGroup`："Every window in the group maintains independent state. For example, the system allocates new storage for any `State` or `StateObject` variables ... for each window that it creates."；plushie："All windows share the same model, `update`, and `view`"。
4. **名词对照**（勿直译）：

   | 想表达的东西 | 正确对应 |
   |---|---|
   | SwiftUI `App` | plushie 可执行文件的 `main()` / `plushie.start` 调用 —— **不是** `App(model,msg)` |
   | SwiftUI `Scene` / `WindowGroup` | plushie `view` 返回的 window 节点（但状态语义不同，见上） |
   | plushie `App(model,msg)` | Elm `Program` / iced `Application` —— callback 配方；SwiftUI 无一等值 |

5. **对 try_plushie 的推论** `[推断]`：三次 `plushie.start` = 同一个 BEAM OS 进程内三棵 supervisor 子树；既不是 SwiftUI 意义的三个 app，也不是三个 OS 进程。

---

## 7. 来源索引

**官方（一手）**
- `https://www.erlang.org/doc/apps/erts/erl_cmd.html` —— `+S` / `+SP` /
  `+SDcpu` / `+SDPcpu` / `+SDio` / `+sbt` / `+stbt` / `+sct` / `+scl` / `+sub`
  / `+sfwi` / `+IOs`、绑定类型表、默认数、运行时 system_flag
- `https://www.erlang.org/doc/apps/erts/erl_nif.html` —— dirty NIF、
  `enif_consume_timeslice`、`enif_schedule_nif`、1ms 规则
- `https://hexdocs.pm/plushie_gleam/app-lifecycle.html` —— init/update/view/
  subscribe/settings/window_config/on_renderer_exit、supervision、panic 恢复
- `https://hexdocs.pm/plushie_gleam/async-and-effects.html` —— command.task /
  command.stream / effect / 同 tag 取消 / nonce 校验 / renderer 重启时
  async 存活而 effect 取消
- `https://hexdocs.pm/plushie_gleam/shared-state.html` —— 多 renderer 各带一个
  runtime、shared actor、stdio / iostream 传输、dispatch_event（§6.3：其中
  "N MVU loops, one per user" 并非官方原文）
- `https://developer.apple.com/documentation/swiftui/app` —— SwiftUI `App`：
  entry point、`main()`、one entry point per app、body: some Scene
- `https://developer.apple.com/documentation/swiftui/scene` —— Scene：
  "life cycle managed by the system"
- `https://developer.apple.com/documentation/swiftui/windowgroup` —— WindowGroup：
  每窗口独立 `@State` / `@StateObject` 存储
- `https://plushie-ui.com/` —— SDK 语言列表（无 Elm）、双渲染宿主、部署形态
- `https://docs.rs/crate/plushie/0.7.0` —— direct vs wire 模式
- `https://hexdocs.pm/gleam_otp/0.16.1/gleam/otp/task.html` —— task 历史 API
  （0.16.x；**v1.0.0-rc1 已移除**）

**本地源码（实证）**
- `try_plushie/build/packages/plushie_gleam/src/plushie.gleam:186-279`
- `try_plushie/build/packages/plushie_gleam/src/plushie/bridge.gleam:1-37,446-462`
- `try_plushie/build/packages/plushie_gleam/src/plushie/runtime.gleam:2334-2390`
- `try_plushie/build/packages/plushie_gleam/src/plushie/renderer_port.gleam`
- `try_plushie/src/try_plushie.gleam:774-793`；`src/live_feed.gleam:116,126`；
  `src/config.gleam:53`
- `speak_engl/platforms/desktop/src/desktop/plushie_coach_screen.gleam:1-60`；
  `src/desktop/voice.gleam:311,459,563`
- `speak_engl/platforms/desktop/build/packages/whisper_cpp/native/whisper_cpp_native/src/lib.rs:332,465`
- `glibe/src/glibe/app/runtime.gleam:78-80`；`glibe/docs/RULINGS.md:978-1030`
- `bar_stream_chart/gleam.toml`；`src/bar_stream_chart.gleam:8`

**运行时采样**
- `/tmp/erlflags_probe`（`ERL_AFLAGS` 生效，exit 0）
- `sample` pid 31540（renderer，10 线程：8 tokio + 1 writer + 1 NSEvent）
- `sample` pid 98850（BEAM，8 erts_sched_ + 8 erts_dcpus_ + 10 erts_dios_）
- `pgrep -fl "build/plushie/bin"` ⇒ 3 个 renderer 子进程
