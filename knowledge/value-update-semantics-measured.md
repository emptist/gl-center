# Gleam vs Swift：数据模型对架构的影响（2026-12-07 实测）

Canonical name: `/Users/jk/gits/gl-center/knowledge/value-update-semantics-measured.md`。
按本中心 §1/§2/§5 的 single-file hard-link 惯例散发；禁止 symlink，编辑一律 in place。

**这份文档回答什么**：业主提出的一条具体技术观察——

> *"gleam比较麻烦的一件事：没办法更新field，永远需要新建一个value，swift struct没有这些麻烦，
> 用var 定义即可；这样glibe里面最新设计，先用中间状态计算指标最后装入databar就完全不需要了，
> 直接原地更新即可。代码大大简化。"*

**结论先行**：`[推断]` 这条观察成立，而且**比"代码简洁"更强——它是一条可量化的性能差异**，
根因在 BEAM 的 record update 语义，不在"风格偏好"。

---

## 1. 根因：Gleam 的 record update = 整 tuple 复制

`[源码]` `glibe` 的 `DataBar` 是 **26 字段**的大 record（`src/glibe/databar.gleam:76-170`）。
Gleam 没有可变字段，`DataBar(..b, sma_medium: v)` 只能**构造新 record**；在 BEAM 上这等于
**复制整个 26-word tuple**。

`[源码]` `compute_bar`（`src/glibe/indicator.gleam:77-113`）每根 bar 做 **8 次 record 复制**：

| # | 位置 | 操作 |
|---|---|---|
| 1–5 | `sma.gleam:91-95` | 5 次 `DataBar(..bar, sma_*: value)` |
| 6 | `bollinger.gleam:135` | `write_band` 写 7 条带 + 3 个 σ 字段 |
| 7 | `kdj.gleam:64` | 写 k/d/j |
| 8 | `kdj.gleam:70` | 写 m（经 `sma_stream`） |

`[实测]` 合计 = **26 字段 × 8 次 = 每 bar 208 个 word 的复制 + GC 压力**。

`[推断]` Swift 的 `var` struct 是**真原地更新**：赋值只写被改的字段，**没有 tuple 复制，
没有 GC 压力**。所以这不是"写法不同"，是**运行时成本不同**。

---

## 2. glibe 为此付出的设计代价

`[源码]` `glibe` 的 R92 裁决（`docs/RULINGS.md` R92「定案汇总」）把指标过程状态**移出**
宽 `DataBar`，改为**一个小 dict**，流末**一次性组装**扁平 `DataBar`：

> `src/glibe/indicator_state.gleam` 头部：
> *"indicator process state moves OUT of the wide `DataBar` record into ONE small dict,
> so the stream computes into a small structure and assembles a flat `DataBar` once at the
> end instead of copying the 26-field record eight times per bar."*

`[源码]` 关键设计约束（也是 Gleam 特有的）：

> *"ONE dict, key = `IndicatorKey`, one entry per indicator. The value is a FIXED-SHAPE
> tuple: **Gleam's `Dict` requires one value type**, so all entries share
> `IndicatorState`; each indicator interprets only the slots its recurrence needs."*

`[推断]` 也就是说，这个设计里有一部分复杂度是**语言强加的**：Gleam 的 `Dict` 只能存同一种
value 类型，所以各指标状态必须塞进同一个定长 tuple，再由每个指标"只解释自己那几个槽位"。
Swift 里可以直接 `struct KDJState { var k: Double; var d: Double; ... }` +
`struct IndicatorState { var kdj: KDJState; var sma: SMAState; ... }`——**每指标一个真正的
类型**，不需要"共享槽位 + 各自解释"的约定。

---

## 3. 实测数字

`[实测]` 来源：`glibe/docs/ISSUE-2026-12-06-perf-state-dict.md`。纯 Erlang 计时
（`erlang:monotonic_time(microsecond)`，绕过 gleam escript 包装开销），26 元素 tuple 模拟
`DataBar`。**公平对照**：两边做完全相同的 float 运算，唯一差异是

- OLD = 每轮 8 次 `setelement`（= 8 次 record copy）
- NEW = 8 个值留在局部变量，循环末 `assemble` 一次构造（1 次 copy）

| N | OLD 8×copy | NEW 1×assemble | 比值 |
|---|---|---|---|
| 20,000 | 4774 / 4531 / 4885 µs | 164 / 155 / 156 µs | **29.1 / 29.2 / 31.3×** |
| 200,000 | 48064 / 46218 / 47754 µs | 1577 / 1719 / 1698 µs | **30.5 / 26.9 / 28.1×** |

`[实测]` 比值稳定在 **27–31×**，与样本量无关（线性）。

`[实测]` 附带发现（**非公平对照**，仅方向指示）：把状态从"不断膨胀的 `databar_dict`"
（每轮 `dict:store` 让 dict 增长）换成"每指标一个固定 key 的小 dict"，即使 NEW 每轮多做
16 次 dict 操作，仍快约 **38–48×**。这揭示了一个独立成本：**用承载全部历史的大 dict 存过程
状态，dict 操作本身随规模变贵**；每指标一个小 dict（R92 方案）规避了这一点。

`[实测]` **原文档的诚实边界声明**（照抄，不美化）：

> *"27–31× 是**隔离 record copy** 的理论上限；真实 `databar_processing` 还含
> leaf/branch/strategy 等步骤，整管线的端到端加速比会低于此数。要在真实管线上量化，
> 需在实现完成后用 `desk_ingest` 真实数据做 A/B。"*

---

## 4. 迁移到 Swift 会发生什么

`[推断]` **Swift 里整个"中间态 → 末次组装"的设计都不必存在**：

| Gleam（glibe 现状） | Swift |
|---|---|
| 每根 bar 8 次 `DataBar(..b, f: v)`，每次复制 26 word | `bar.smaMedium = v` —— 一次字段写，零复制 |
| 需要 `indicator_state.gleam` 这个中间 dict | **不需要**：直接写进 struct 字段 |
| 需要"每指标一个固定 key 的小 dict"来避免大 dict 变贵 | **不需要**：struct 字段是定长槽位，不随历史增长 |
| 各指标状态塞进共享 `IndicatorState` tuple，各自解释槽位 | 每指标一个真正的 Swift `struct` |
| 流末 `assemble` 一次扁平 `DataBar` | **不需要**：那个 record 就是 `var` 本体 |

`[推断]` 净效果：**代码路径变短**（去掉中间容器 + 去掉末次组装 + 去掉槽位解释约定），
**且每 bar 的复制成本从 208 word 降到 0**。

`[推断]` 而且这**不限于 chart**：`glibe` 里凡是"反复构造宽 record"的代码都受益。这是
**语言选择影响架构**的一个干净例子——不是"Gleam 写起来啰嗦"，而是"**Gleam 的 record 语义
逼出了一个本来不需要的架构层**"。

---

## 5. 对既有裁决的影响

`[推断]` **R92 本身在 Gleam 内部仍然正确**——它是在 Gleam 语义下的最优解，27–31× 是实测的。
但它的**前提**是"语言不能原地更新"。一旦换成 Swift，**前提消失，方案随之失去必要性**。

`[推断]` 所以这不是"R92 错了"，而是"**R92 解决的是一个换语言后不存在的问题**"。迁移时
应该整体撤销中间态设计，而不是把它一并搬过去。

`[推断]` 对 `bar_stream_chart` 的对应物：Gleam 版 `push_generating` 返回
`#(Chart, GeneratedShapes)`——**必须返回新 Chart + 新形状**，因为不能改旧 Chart。
Swift 版（`bar-stream-chart-swift`）的 `push` 是 `var chart` 原地推进，形状 prepend 进
数组。语义相同，成本不同。

---

## 6. 未验证的部分（诚实边界）

- `[推断]` Swift 侧**尚未做等价的对照计时**。27–31× 是 Gleam 侧的实测；"Swift 侧零复制"
  是从语言语义推出的，**没有实测数字**。若要落码，应做同样口径的对照
  （同样的 float 运算，OLD = 8 次 record copy，NEW = 8 次字段原地写）。
- `[推断]` 端到端管线的加速比**未知**，理由见 §3 的边界声明。
- `[实测]` 本项目（try_plushie）**未使用** glibe 的中间态设计——`bar_stream_chart` 是
  独立包，其 `push` 语义与本议题无关。影响面在 `glibe` / `glib`。

---

## 7. 相关文件

- `glibe/docs/ISSUE-2026-12-06-perf-state-dict.md` — 27–31× 的原始实测
- `glibe/docs/RULINGS.md` R92 — 「定案汇总」，中间态设计的裁决
- `glibe/src/glibe/indicator_state.gleam` — 中间态容器与其设计说明
- `glibe/src/glibe/databar.gleam:76-170` — 26 字段的 `DataBar`
- `glibe/src/glibe/indicator.gleam:77-113` — `compute_bar` 的 8 次复制
