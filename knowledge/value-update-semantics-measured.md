# Gleam vs Swift：数据模型对架构的影响（2026-12-07 实测；2026-12-08 业主更正，见 §0）

Canonical name: `/Users/jk/gits/gl-center/knowledge/value-update-semantics-measured.md`。
按本中心 §1/§2/§5 的 single-file hard-link 惯例散发；禁止 symlink，编辑一律 in place。

**这份文档回答什么**：业主提出的一条具体技术观察——

> *"gleam比较麻烦的一件事：没办法更新field，永远需要新建一个value，swift struct没有这些麻烦，
> 用var 定义即可；这样glibe里面最新设计，先用中间状态计算指标最后装入databar就完全不需要了，
> 直接原地更新即可。代码大大简化。"*

---

## 0. 业主更正（2026-12-08，最高优先级）：这是特性，不是缺陷

**本节改写本文档原先的定位。** 业主 2026-12-08 指出：开头引用的那句把"不能原地更新"写成
"麻烦"，这个措辞**不准确**——它**是特性，不是缺陷**：BEAM 是为**分布式计算**设计的，
不可变值正是分布式并发零成本、零锁、零竞态的来源。业主原话：

> *"that is feature but not bug, since BEAM is for distributed computing.
> It is the strength of Gleam but not its weakness."*

`[源码]` 本地依据在业主自己的裁决档案里（`glibe/docs/RULINGS.md`）：

> `:1015` — *"值并非「不在内存里」：值在每个进程自己的堆里，不可变、发消息时复制、
> 进程间不共享；所以没有锁、竞态、死锁。"*

> `:5763` — *"实现完整的严格type系统，纯粹functional，以及无成本的分布式并发，堪称奇妙。
> BEAM也是唯一做对分布式计算的。"*

> `:5757` — *"换句话说，我用了几十年时间，从Smalltalk出发，归宿到BEAM，以后不会再变化了。"*

**因此本文档不是"Gleam 的短板清单"，而是一次适用性判定**：不可变性在**分布式**场景是
净收益，在**单进程**流水线里只付成本、不收收益。`sib` 是单进程 Apple 桌面应用，所以那里
选 Swift 的 `var`——这不是说 Gleam 弱，而是说**两者各自对准的是不同目标**。

**结论先行（更正后）**：`[推断]` 业主的观察在**单进程流水线**这个范围内成立，而且**比"代码
简洁"更强——它是一条可量化的性能差异**，根因在 BEAM 的 record update 语义，不在"风格偏好"。

**§0 之后的每一次测量都请连着这一节读**：27–31× 量的是**单进程**流水线里的复制成本，
不是"不可变性这笔交易不划算"的证明。

---

## 1. 根因：Gleam 的 record update = 整 tuple 复制

`[推断]` **这一节量的是收益侧的成本，不是缺陷。** 不可变 + 消息复制换来的是 §0 里 BEAM 的
"无锁、无竞态、无死锁"。**在真正用上这份并发语义的系统里，下面的 208 word 复制是被买下来的
成本，不是浪费。** 本节之所以能量到，是因为 `glibe` 的 bar 流水线是**单进程**的：它没有用到
不可变性换来的那份好处，于是只承担了它的代价。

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

## 2. glibe 为此付出的设计成本（其代价只在单进程目标下成立）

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

`[推断]` "语言强加"的准确含义要写对：它强加的不是缺陷，而是**Gleam 语义的一致性要求**——
不可变 + 单值 `Dict` 是分布式并发免锁的前提。在**分布式**目标下，这个中间态层正是 BEAM
语义想要的形状；在 `glibe` 当前的**单进程**目标下，它才只是纯成本（§0 更正）。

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

## 4. 迁移到 Swift 会发生什么（前提：目标确为单进程）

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
**语言选择影响架构**的一个干净例子——但方向要写对：不是"Gleam 写起来啰嗦"，
而是"**单进程目标下，Gleam 的不可变 record 语义逼出了一个只为复制成本存在的中间态层**"。
在分布式目标下，同一条语义是免锁并发的来源（§0 更正、§2）。

---

## 5. 对既有裁决的影响

`[推断]` **R92 本身在 Gleam 内部仍然正确**——它是在 Gleam 语义下的最优解，27–31× 是实测的。
但它的**前提**是"目标确为单进程"。换成 Swift 的单进程桌面应用（`sib`）后，**前提消失，
方案随之失去必要性**。`[推断]` 这不构成对 Gleam 语义的否定：换成 BEAM 的分布式目标，
同一前提依然成立，中间态层依然是正解。

所以这不是"R92 错了"，而是"**R92 解决的是一个换语言后不存在的问题**"。迁移时
应该整体撤销中间态设计，而不是把它一并搬过去。`[推断]` 边界要说清：撤销的理由是**目标
换了**（单进程桌面应用），不是**语言错了**——同样的中间态在 BEAM 的分布式目标下依然
是正确的形状（§0）。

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
- `[实测]` **适用范围**：27–31× 量的是**单进程**热循环里的 record 复制成本。不可变性在
  分布式场景换来的免锁并发**不在**这个测量里，也未被本文档否定（§0、§2）。
- `[实测]` 本项目（try_plushie）**未使用** glibe 的中间态设计——`bar_stream_chart` 是
  独立包，其 `push` 语义与本议题无关。影响面在 `glibe` / `glib`。

---

## 7. 相关文件

- `glibe/docs/ISSUE-2026-12-06-perf-state-dict.md` — 27–31× 的原始实测
- `glibe/docs/RULINGS.md` R92 — 「定案汇总」，中间态设计的裁决
- `glibe/src/glibe/indicator_state.gleam` — 中间态容器与其设计说明
- `glibe/src/glibe/databar.gleam:76-170` — 26 字段的 `DataBar`
- `glibe/src/glibe/indicator.gleam:77-113` — `compute_bar` 的 8 次复制
- `glibe/docs/RULINGS.md:1015` — 业主记的 BEAM 值语义：每进程独立堆、不可变、发消息
  时复制、进程间不共享 → 没有锁、竞态、死锁（§0 更正的本地依据）
- `glibe/docs/RULINGS.md:5763`、`:5757` — 业主的选型理由：严格 type + 纯 functional +
  无成本分布式并发；"从Smalltalk出发，归宿到BEAM，以后不会再变化了"
