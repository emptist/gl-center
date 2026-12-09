# plushie 跨平台能力实测与配套库选型（2026-11-14 → 2026-11-21）

Canonical name: `/Users/jk/gits/gl-center/knowledge/plushie-cross-platform-measured.md`.
按本中心 §1/§2/§5 的 single-file hard-link 惯例散发；禁止 symlink，编辑一律 in place。

**这份文档回答什么**：一个 Gleam/BEAM 为主的项目，要做跨平台 GUI（桌面 + 可能的 web），
能不能用 plushie、能力到哪、配套库（图表栈 / renderer / 数据格式 / 实时取数）怎么选。**它
提炼自 `tools_ib/try_plushie` 这个技术实验室**——业主定性：那是**基础技术实验室**，交易/
分析只是拿来测 plushie 的题材，**其设计与逻辑不应被借鉴**；这里只沉淀 **plushie 能力**
与 **配套库对比和选择结果**。

证据等级沿用 try_plushie 架构文档约定：`[源码]` 亲自读过并附出处 / `[官方文档]` /
`[实证]` 本机跑过 / `[二手]` / `[推断]`（推断不得当结论）。本文每条尽量带等级与出处。
完整逐条论证在 `tools_ib/try_plushie/plushie-architecture.md`（单一事实来源，尤其 §1 速查、
§3–5、§14–16、§30–42）；本文是给兄弟项目的**结论提炼**，不是替代它。

---

## 1. 一句话结论

- **plushie 不是 GUI 框架，是 iced 的跨语言协议适配层**：TreeNode/Props ↔ iced `Element`，
  预编译 Rust renderer + wire 协议，让 Gleam/Elixir/Python/Ruby/TS 等写 view。`[源码]`
- **桌面路径已实测可用**（native 窗口 / 六层 canvas 逐 bar 增量 / 多窗口并发 / 官方菜单 /
  headless 真渲染）。**Web/WASM 同源可行但未实测成熟度**。`[源码]+[实证]`
- **业主实践裁决**：*"经过实践，证明 plushie 是不错的，我的项目中会用他作桌面应用（他甚至
  也可做 web 应用），用 mob 做移动应用。"* → plushie 定为桌面/web 方案，移动另选 mob。`[业主]`
- 因此：**Gleam/BEAM 主、图表是配角 → 用 plushie**（配 `ChartSpec` 隔离层）；**Rust 主、
  图表/交互是核心 → 直接用 upstream iced**。这不是偏好，是两条不同的主语言前提。`[裁决]`

## 2. plushie 能力实测（已验证，非清单想象）

| 能力 | 结论 | 证据 |
|---|---|---|
| 开窗口/渲染 | `gleam run` 直接开原生窗口；renderer 是**官方预编译二进制**，**无需 Rust 工具链** | `[实证]` §16 |
| 控件/布局/样式/主题/动画 | 38 控件构造器、canvas、flex/grid/pane_grid/overlay、23 样式模块、语义 token 主题、tween + 物理弹簧 | `[源码]` 能力矩阵 |
| Canvas 2D | rect/circle/line/text/path/group/transform(translate·rotate·scale·clip)/image/svg/gradient/interactive | `[源码]` |
| **单 bar 增量** | 协议 `Patch{ops}` + `tree.diff`（ID-keyed）+ 渲染侧分层 `content_hash` + iced `canvas::Cache` → **不用自造缓存**；实测单根插入 4 层 `insert=1/3/1/3`、`remove=0`、`replace_node=0` | `[源码]+[实证]` §4 |
| 多图隔离 | 两张图各推一根，另一张子树 **0 patch**（12 vs 0）——`view` 一次调用 ≠ 整图重画 | `[实证]` §18 |
| 多窗口真并发 | 官方多窗口正解 = **一次 `plushie.start` + `view -> List(window)`**，所有窗口共享同一 model/update/view（composition-patterns 逐字）；多 runtime 对应**多 renderer / 多客户端**（当前版 shared-state："One app, many windows"）。try_plushie 三 App 是实测形状，非官方多窗口正解；详见 `beam-plushie-concurrency-measured.md` §6 | `[官方]+[实测]`；本行旧引文「N MVU loops, one per session」不在当前官方 guide 16，已撤 |
| 窗口切换/菜单 | 官方 `command.focus_window(id)`；菜单 = **View 组合**（`overlay` + 条件渲染 + `a11y.Role.Menu/MenuBar/MenuItem` + `ContextMenu`），**没有单一 menu API ≠ 没能力** | `[官方源码]` §35–37 |
| 交互事件 | 缩放/平移/拖拽/tooltip/命中/clip/滚轮 **canvas 协议内建**（`on_scroll`/`on_move` + Transform）；几何（可见区间、轴刻度、价格↔像素含对数）仍要 Gleam 侧算 | `[源码]` §4.4、§13.2 |
| 测试 | `plushie/testing` 三后端：mock / **headless（真实软件渲染）** / session；双后端回归可靠 | `[实证]` |
| a11y 边界 | `command.announce` = **读屏器播报，不是 TTS**；真 TTS/STT 走 BEAM（Port/NIF） | `[源码]` §4.7 |
| 媒体边界 | **无音频/视频 widget**；视频帧可走 `ImageOp` 位图通道，声音走 BEAM 侧；HTML 要自编 wry widget | `[源码]` §4.7、§13.1 |

**默认 wire = MessagePack**（`BinaryVal` 原生 binary）；JSONL 仅调试。`[源码]`

## 3. 配套库对比与选择结果

### 3.1 图表栈（§5）：渲染宿主才是约束，不是语言

| 项目 | 方案 | 宿主 |
|---|---|---|
| glib | TradingView Lightweight Charts v5（`priv/lightweight-charts.js`），SSE `series.update` 单 bar | 浏览器 |
| glibe(visu) | LWC v4.2.3 + Phoenix LiveView | 浏览器 |
| ibOptions | Bokeh 3.8.1 + streamlit | 浏览器 |
| Plotto（纯 Elixir/SVG） | CandlestickChart + LineChart | BEAM 静态 SVG |
| **本项目** | **plushie canvas 六层自绘** | **plushie 原生窗口** |

- **Bokeh**：一等 API 只有 Python，运行时是 TypeScript(BokehJS)；官方 known bindings 无
  Erlang/Elixir/Gleam；连静态导出都要 headless browser。准确说它是 **Python + TS 双语言项目**。
  卡住 plushie 的不是语言而是 **DOM 挂载点**。`[官方文档]` §5
- **Plotto 边界**：无对数轴（`axis.ex` 的 log 选项被静默忽略）、batch 整图、无 zoom/pan、
  tooltip 只在浏览器 DOM 生效。只能当静态几何来源。`[实证]` §5
- **结论**：BEAM 侧最好（Plotto）也只有静态 K 线，无交互；Rust 侧（§3.2）能力高一个量级。
  选 plushie canvas 自绘 + `ChartSpec` 隔离，是为了**不换主语言、不另开浏览器当主界面**。

### 3.2 Rust 图表库（§15）：有强库，但桥不是 import

- **feather-charts 0.2.0**：iced 0.14，LWC 的 Rust 移植——6 类 series、多 pane、pan/zoom/
  crosshair、**对数轴**、**latest-bar updates**、markers/screenshot。
- **lumen-charts 2.0.2**：Vello+wgpu + C-ABI，自报 LWC v4/v5 对齐 94%，多语言 SDK。
- **charts-rs 2.3.0**：无 GUI 依赖，输出 SVG/PNG，29 图表含 Candlestick + 对数轴，绘制 <1ms。
- 但「Rust 有库」≠「Gleam 能直接用」：中间隔的是**桥**（NIF / 自编 renderer / 像素通道），
  没一条零成本。**自编 renderer 恰好放弃 plushie 对 Gleam 最大卖点「无需 Rust 工具链」**。
- **决策闸门**：图表/交互是核心 → Rust 主栈更顺；图表是配角 → plushie + `ChartSpec`。§15.7

### 3.3 iced 生态与谱系（§14）

- 严格意义「基于 iced 的框架」只有两条：**libcosmic**（Rust 桌面平台，vendored iced fork）
  与 **plushie**（跨语言协议层，同样 vendored fork）。两者都钉源码而非 crates.io 依赖，
  因为 iced 作者不承诺 API 稳定（awesome 清单里项目锁在 9 个版本上＝API 漂移实证）。
- **toddy = plushie 前身**（hex 0.3.0 的 `toddy-elixir` README 标题就是 `Elixir Plushie SDK`），
  不是竞品。`[实证]` §14.3
- 主语言是 Rust → 用 **upstream iced**（不要 plushie fork）；主语言 Gleam/BEAM → plushie。§14.6

### 3.4 renderer 二进制来源（§16）

- 四个名字分清：**plushie**(协议栈总称) / **plushie-renderer**(真正开窗口的 Rust 可执行) /
  **plushie_gleam**(Gleam SDK) / **cargo-plushie**(**仅构建期**、从源码造 renderer 时才用)。
- 不引入 Rust custom widget → 走**预编译 stock 二进制**，永远不需要 cargo；一旦引入，
  `cargo plushie download` 会被拒绝，必须自己 `cargo plushie build`（严格版本对齐）。§16.1
- 必须在**项目根**执行：`binary.find()` 候选路径相对项目根。`bin/plushie-renderer` symlink
  断链是 SDK 小瑕疵，不影响运行。§16.2

### 3.5 实时取数与数据格式（本项目实证，结论可复用）

- **实时行情**走 BEAM 的 httpc/WebSocket → 统一喂 glib 的 `ingest.feed` 单 bar 管道；
  按周期「频繁读取、有限采信」，**只采信新收盘根**，水位线过滤整窗重放（否则同一分钟暴涨
  N 根）。实现见 §42（思想是业主 law 16，不是抄某一版 JS）。`[实证]`
- **Binance kline stream**：推**当前 forming kline** 每 1/2 秒一次，`k.x` 判收盘；**每个
  interval 直供成品 kline，不需要"小 bar 合成大 bar"**（合成只服务 IB 的 5s realtime）。
  一手官方证据见同目录 `binance-api-measured.md`。
- **数据源专属类型**：provider 的 bar 必须按周期定义成**变体**（`BinanceKlineOneMinute`…
  `OneMonth`），`to_sourcebar(kline)` **不接受 interval 参数**，穷举变体一对一映射——
  grade 由变体携带，不由调用方声称。单构造器 + interval 参数是错误形态。见
  `binance-api-measured.md` §7。
- **内部存储格式**：**ETF term（`term_to_binary`）优先于 JSON**——「让类型自己说话，不为
  它补一层 codec」；2 个 external、零手写 codec、73B/bar vs JSON 98B。见同目录
  `etf-format-choice-measured.md`。JSON 只在真有跨生态读者或人工 inspection 时才选。

## 4. 取经顺序与红线（避免重蹈覆辙）

- **取经顺序**：业主原话 > glibe 已落地且测试钉住的代码 > glib 文档里的指导记录 >
  glib 代码（仅参考，错误多、JS 依赖、已停更）。见 §41 / `binance-api-measured.md` §8。
- **两条反复踩的坑**：①「没有单一 API」≠「没能力」（菜单/并发都是 View/runtime 组合）；
  ② 说框架做不到之前先读官方文档与源码——多次因不读书把手写 bug 说成框架限制。
- **实验方法**：遇能力问题下钻到 iced（Rust）源码/docs 核实；结论带证据等级；性能数字
  先实测、先确认单位（曾把 `monotonic_time` 纳秒按微秒除，编出 18.7 秒的假瓶颈）。
