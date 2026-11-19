# Binance Spot API — kline stream 一手取证（measured 2026-11-19）

**证据采集：2026-11-19。**本文回答一个具体问题：**Binance 的 kline API 会不会像 IB realtime
那样，把"可供本地合成的小周期原料"推给你？**答案是**不会**——它直接推每个周期的成品 kline，
且持续推的是"当前正在形成"的那一根，靠 `x` 字段区分是否收盘。

适用对象：任何用 Binance spot 做 K 线、并纠结"要不要自己把 1m 合成 5m / 要不要轮询兜底"的
Gleam / BEAM 项目。本文只陈述**官方文档原文 + 第三方实测**，实现取舍在文末单列并标明证据等级。

---

## 1. 一手源怎么拿到的（先讲取证，再讲结论）

诚实起点：起初我**只转述过项目 `config.gleam` 注释里写的官方链接**，没有真正 fetch 原文，
也没有找第三方报告。这是"转述当事实"。补齐过程：

| 尝试 | 结果 |
|---|---|
| `curl https://developers.binance.com/docs/binance-spot-api-docs/web-socket-streams` | 超时 / CONNECT 502 |
| `curl https://developers.binance.com/legacy-docs/binance-spot-api-docs/web-socket-streams` | 超时 / 502 |
| `curl https://binance-docs.github.io/apidocs/spot/en/#websocket-market-streams` | HTTP 200 但仅 355 字节的跳转 stub，无正文 |
| **`curl https://raw.githubusercontent.com/binance/binance-spot-api-docs/master/web-socket-streams.md`** | **HTTP 200, 27021 bytes — 一手原文到手** |

仓库身份用 GitHub API 独立核实，不是靠 URL 猜：

```
curl -sSL "https://api.github.com/repos/binance/binance-spot-api-docs" \
  | grep -E '"full_name"|"description"'
# "full_name": "binance/binance-spot-api-docs"
# "description": "Official Documentation for the Binance Spot APIs and Streams"
```

复核命令（任何人可重跑，不依赖我的转述）：

```
curl -sSL -o /tmp/binance_ws_official.md \
  https://raw.githubusercontent.com/binance/binance-spot-api-docs/master/web-socket-streams.md
sed -n '353,430p' /tmp/binance_ws_official.md
```

> **教训**：搜索引擎返回的摘要**不是**"官方原文"。把摘要写成"官方原句"是弱证据冒充一手。
> 一手 = 能逐字复核到行号的原始文件。

---

## 2. 官方原文逐字（Kline/Candlestick Streams）

以下均为 `web-socket-streams.md` 原文，行号可直接对照上面复核命令的输出：

- **`:355-356`** — *"The Kline/Candlestick Stream push updates to the **current**
  klines/candlestick every second in `UTC+0` timezone"*
  → 推的是 **forming（当前正在形成）** 的那根，不是一根.new 的完成根。
- **`:383`** — *"**Update Speed:** 1000ms for `1s`, 2000ms for the other intervals"*
  → 每 1 或 2 秒推一次**同一根**的更新，直到它收盘；不是每 1 秒一根新 bar。
- **`:362-377`** — interval 闭集：后缀 `s/m/h/d/w/M` = seconds/minutes/hours/days/weeks/months，
  明列 `1s,1m,3m,5m,15m,30m,1h,2h,4h,6h,8h,12h,1d,3d,1w,1M`。
- **`:400`** — `"x": false, // Is this kline closed?`
  → `x=false` forming，`x=true` 收盘。**只认 `x==true` 那一帧**才是一根完成 bar。
- **`:60-61`** — *"The base endpoint `wss://data-stream.binance.vision` can be subscribed to
  receive **only** market data messages"* —— 纯行情端点，本项目 `config.host_ws` 用的正是它。

**这直接判了"合成"的适用性**：Binance 对**每个 interval 都直接推现成 kline**（含 1m），
不需要也不应该做 `five_second_to_one_minute` 这类小周期→大周期合成。与 glib §1.20 /
glibe `binance/kline.gleam:56-69` 的裁决 *"provider 直接提供的周期照单全收，no 自产自销"*
一致。

---

## 3. 它像 IB 那样推吗？——机制根本不同

| | IB realtime | Binance spot kline stream |
|---|---|---|
| 推什么 | 固定 **5 秒** bar（`reqRealTimeBars` 只支持 5s） | 订阅哪个 interval 就推哪个的 **current/forming kline** |
| 频率 | 每 5 秒一根新 bar | 每 1000ms(1s) / 2000ms(其余) 推**同一根**的更新，直到 `x=true` |
| 收盘标志 | 无（5s 根本身即完成） | `k.x`：forming=`false`，closed=`true` |
| 多周期 | 需 `five_second_to_*` 从 5s 合成 | 端点直接提供 9 个 grade，一对一 `to_sourcebar` |

> **证据等级**：Binance 列 = 一手官方原文（§1-2）。IB 列 = **二手**（glibe memory 转述的
> TWS API 说法），本文作者**未**亲自 fetch Interactive Brokers 官方 `reqRealTimeBars` 页。
> 引用 IB 列时请据此降级。

**结论**：Binance **不**给"5 秒原料让你合成"。要的是 `x==true` 那一帧。因此
**不需要"整窗轮询重放"来兜底**——API 根本不留这种缺口。

---

## 4. 第三方实测报告（非官方，证据等级低于官方文档）

- GitHub `owomocha/hidden-1s-candles`，2026-09-06 复测（首测 2026-08-06）：覆盖 22 家交易所、
  48 次 REST probe、15 次 WS probe，并把 60 根 1s 折叠成 1m 与交易所自己的 1m 对比。
- 对 Binance spot 的实测：`interval=1s` **官方文档化**，REST 历史可回溯至 2017-08-17，
  WS `@kline_1s`，折叠校验 *"match on all five"*（open/high/low/close/volume 全中）。
- 对实现的意义：它独立验证了合成算法 = 首根 open / max high / min low / 末根 close / 求和 volume，
  与 seib `_fillIn`、glibe `accumulate` 同构。**但** Binance 直供各周期，本项目不用合成——
  这份报告只证明"若要做，算法是对的"，不是"必须做"。

> 证据等级：官方一手 > 第三方实测 > 推断。第三方数据未经本文作者逐笔复现，仅作交叉印证。

---

## 5. 由此得到的实现取舍（这是"所得"，不是官方规定）

以下几条是**从上面证据推出的结论**，归属本项目决策，不是 Binance 官方要求：

1. **WS 滤波方向正确**：只放行 `x==true` 收盘帧；未收盘帧是同一根 bar 的重复更新，喂进去会
   把累计量当增量重复计入（对照 glib DESIGN.md *"One SourceBar per bar, at bar close — not
   one per tick"*）。
2. **不要整窗重放**：某实现每 5s 拉回最近 200 根全部 emit，而 gate 的 `dealt_with_last`
   只比对列表 head 一根 → 其余 ~199 根旧 bar 被当新 bar 重复归档。实测同一批 bar emit 两次，
   归档数 **2 → 4**。方向来自业主 law 16"频繁读取，有限采信"（只喂新收盘根）；
   glib `binance_trading_ffi.mjs:269-280` 曾用 `lastFedDate[sym]` 水位线 + `bar_epoch_ms(b) > lastFed`
   过滤 fresh——**仅作历史思路参考，不是范本**：glib 代码错误多、JS 依赖、已停更，
   具体实现须按本项目事实 + compiler 实证自建（见 §8：glib 只取指导不取代码）。
3. **合成只服务 IB**：`five_second_to_*` 存在的前提是 provider 只给 5s 原料。Binance 直供成品，
   不触发该前提。

---

## 6. 一句话给兄弟项目

> Binance spot 不是"推实时数据让你自己组装"，而是"每个周期都推成品，forming 期间每 1-2s
> 刷新同一根，`x=true` 即收盘"。**接 `x==true`、用 `lastFedDate` 水位线去重、不要合成、不要
> 整窗重放。**原文可逐字复核（§1 命令），别信任何人的转述——包括本文。

*本文由 try_plushie 项目在核查 Binance API 时整理，经 `ln` 硬链接回该项目 `docs/`；同一 inode，
改一处即改全部。原文出处与行号已随文保存，2026-11-19。*

---

## 7. 数据源专属类型必须是变体（业主裁决，2026-11-19）

兄弟项目若照本文接 Binance，还要遵守一条被反复搞错的类型规则：

> **provider 自己的 bar 类型必须按周期定义成变体**（`BinanceKlineOneMinute` …
> `BinanceKlineOneMonth`），转换函数 `to_sourcebar(kline)` **不接受 `interval` 参数**，
> 穷举变体一对一映射到标准 `SourceBar`。

- **正确参照**：glibe `src/glibe/binance/kline.gleam`，文件头逐字记业主原话（2026-11-13 / R28）：
  *"binance的kline包含很多特殊字段…他们两家的sourcebar绝对不同，要保留原生态，并且各自标准化"*、
  *"基本的构成是 来源+bar名称+时间跨度，是一贯的"*；变体必要性（2026-11-01）：
  *"…无法用timeframe隔离，要混用，所以要变体"*。
- **为什么 `to_sourcebar` 无 interval 参数**：`Interval` 只属于 `Instrument.timeframes` 的 key；
  若转换器收外部 interval，grade 就成了调用方声称的数字，可能与手上 bar 不符——
  *"校服就是变体，通过类型即可知道是什么"*（2026-10-26）。
- **错误形态**：glib `binance.gleam:44` 的**单构造器** + `interval` 参数选变体，被业主判
  *"定义变体才是对的，glib 是错误的，后面进行不下去"*。**不要照它设计**。
- 证据等级：以上均为业主原话 + glibe 一手源码（含 `binance_kline_to_sourcebar_test` 钉住）。

---

## 8. glib 只是参考资料——只取指导，不取代码（业主裁决，2026-11-19）

业主逐字："**glib有部分成功的代码，最主要是记录了大量我的指导，但是也有大量的错误，AI纸上谈兵，计划文档搞了很多，代码完全脱节瞎写。加上依赖JS，已经停止更新，仅作为参考资料了。**"

兄弟项目从 glib 取经时按此分层（这也是对本文 §5 那句"lastFedDate 仅供参考"的依据）：

| glib 里的东西 | 能否作依据 |
|---|---|
| 业主原话（RULINGS / DESIGN / memory 中带 owner 逐字的裁决） | ✅ 一手指导，逐字引用标出处 |
| 文档中的 law / 设计意图 | ✅ 作方向，落地仍需核实 |
| AI 写的代码（`.mjs` / `.gleam`） | ❌ "大量错误、纸上谈兵、代码与文档脱节"，仅知"曾做过"，**绝不照抄** |
| 依赖 JS 的部分 | ❌ 已停更，且 BEAM 项目平台不同，不作移植范本 |

取经顺序：**业主原话 > glibe 已落地且测试钉住的代码 > glib 文档里的指导 > glib 代码（仅参考）**。
本文 §5 提到 glib 的 `lastFedDate` fresh 过滤，正是按这一层处理——"只喂新收盘根"的方向来自
业主 law 16"频繁读取，有限采信"，而不是照抄那段 JS。
