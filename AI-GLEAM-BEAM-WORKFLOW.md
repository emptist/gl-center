# AI Gleam+BEAM 编程项目工作流

Canonical: `/Users/jk/gits/gl-center/AI-GLEAM-BEAM-WORKFLOW.md`（gl-center 根目录，与 `README.md` 平级）。

> **单一文件协议**：本文件用文件级硬链接（`ln`，无 `-s`）消费；canonical 在 gl-center，
> 谁用谁链接，编辑必须 in place，`stat -f '%i %l'` 验证同一 inode。禁目录链接、禁 symlink。
> 已知硬链接位置见文末 §6。README 六要点第 3 条只引用本文件，不复述对照表。

## 0. 适用范围与路线前提

Owner 2026-11-26 六要点第 1 条：**用户新项目将会恪守 Gleam+BEAM，是 30 年编程实践的最终选择**。
逐字根据在 `tools_ib/glibe/README.md:43-45`、`docs/RULINGS.md:5757`：*"我用了几十年时间，
从Smalltalk出发，归宿到BEAM，以后不会再变化了。"* 因此本工作流是所有新项目的默认流程，
不再另起技术路线；BEAM-native（`target = "erlang"`），不引入 JS/webclient/手写 `.erl`/`.mjs`。

## 1. 总览：PDCA → 与两个 skill 的分工

PDCA 的 P（Plan）在前，DCA（Do/Check/Act）在后；PDCA 不是口号，两个 skill 直接对应：
P 阶段用 plan skill `planning-and-task-breakdown`（owner 2026-11-26 点名，见六要点第 3 条），
DCA 阶段用 GDLTDD skill `gleam-document-led-tdd`。两者都要经常维护：有新经验追加到各自
canonical 文件（gl-center README §2/§5 in-place 规则），不另造平行版本。

一句话分工：**P 把工作拆成依赖有序、可验证的任务；DCA 用文档驱动的 RED→GREEN 把每个任务落地。**

## 2. P — 制定计划

### 2.1 两个 plan skill 对照表（唯一一份，README 不再复制）

| 维度 | `planning-and-task-breakdown` | `create-plans` |
|---|---|---|
| 定位 | owner 点名的 plan skill；任务拆解 | 计划即 prompt + 执行纪律 |
| 体量 | 单文件 224 行 | 489 行 SKILL + 10 refs + 8 templates + 11 workflows |
| 强项 | 依赖图定序、垂直切片、每任务 Acceptance/Verify/Deps/Files/Scope、每 2-3 task checkpoint、XS–XL 定尺寸、red flags + 开工清单 | files/action/verify/done 四要素（action 写"做什么+避免什么+为什么"）、2-3 task/context 50% 原子性、偏差 5 规则、BRIEF→ROADMAP→PLAN→SUMMARY 层级 |
| 计划落盘/执行纪律 | 不管 | 管（PLAN.md IS the prompt） |
| 本机实测缺口 | 无 | `~/.claude/skills/expertise/` 不存在、`/run-plan` 命令不存在、3 个 reference 文件缺失 —— 不得依赖 |
| 选用 | P 阶段先用它拆依赖有序、可垂直切片的原子任务，定验收/验证 | 需要写成 `.planning/` PHASE PLAN 文件、并要执行期偏差/原子提交纪律时套它的格式与规则 |

证据（行号来自各自 SKILL.md，实测 2026-11-26）：

- `planning-and-task-breakdown`：plan mode 只读不写码（`:24-33`）、依赖图自底向上（`:35-55`）、
  垂直切片（`:57-77`）、每任务 Acceptance/Verification/Dependencies/Files/Scope（`:79-104`）、
  每 2-3 task 一个 checkpoint 且高风险早做（`:106-123`）、XS–XL 定尺寸（`:125-141`）、
  red flags 与开工前 verification 清单（`:205-223`）。它不管计划怎么落盘、不管执行纪律。
- `create-plans`：PLAN.md 本身就是执行提示词（`:14-25`）、task 四要素 files/action/verify/done、
  action 写清做什么+避免什么+为什么（`references/plan-format.md` 的 `task_anatomy`）、
  "2-3 task / context 50% 上限"原子性（`:27-53`、`references/scope-estimation.md`）、
  偏差 5 规则（`:76-94`）、BRIEF→ROADMAP→RESEARCH→PLAN→SUMMARY 层级（`:377-400`）。
  本机实测缺口如上表，**不要依赖**这些能力，缺就 graceful degradation。

### 2.2 怎样算"计划严密但不啰嗦"

- 两者不互斥，按"拆任务 → 落盘执行"两段用：先用 `planning-and-task-breakdown` 拆任务、定
  依赖顺序与验收/验证；需要写成 `.planning/` PHASE PLAN、要执行期偏差与原子提交纪律时，
  再套 `create-plans` 的格式与规则。
- **计划只写"做什么、按什么顺序、怎么验证完成"**。详细的代码形状、类型、每个 `///` 契约、
  算法与边界，不在计划里预写 —— 那些交给 DCA 的 GD 步在模块 `////`/`///` 里落地，
  避免计划与 GD 双写漂移。
- 开工前逐条对照 red flags / verification 清单（planning-and-task-breakdown `:205-223`）；
  每个任务必须可验收、可验证，任务粒度遵守 XS–XL，超尺寸就再拆。

## 3. DCA — 文档驱动执行（Do / Check / Act）

DCA 用 **GDLTDD skill `gleam-document-led-tdd`**（owner 口称 "gdltdd"）。

- **GDLTDD skill 文档 URL**：
  - WorkBuddy 资料库（跨机器可访问）：`https://www.workbuddy.cn/space/d/8q0gSx7OQ0bHXVxRlL4Iuw`
  - 本机 canonical：`file:///Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`
    （等价路径 `/Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`；
    它与 `~/.workbuddy/skills/gleam-document-led-tdd/SKILL.md` 是同一 inode `341913160`，
    见 gl-center README §2 "The gdltdd skill, shared 2026-11-19"）。
- 该 skill 是**单文件完整 skill**：合法 SKILL.md frontmatter + 正文，无需 `references/` 树。
- Owner 逐字原话与 DCA 六步见 `tools_ib/glibe/.planning/GDLTDD.md:1-8,15-25`。
- **G/D 步**：GD = Gleam Documentation，即每个模块的 `////`（模块级，点名 `.planning` 计划项）
  与 `///`（每个类型/函数项）。先描述再写骨架、测试 RED、逐体 GREEN；详细的类型契约、
  算法与边界在这一步落地，而不是在 P 的计划里。
- **六门禁**固定：format / check / test / docs / export / `--warnings-as-errors`（WAE），
  均以 0 为通过；真跑证据 + SUMMARY 收口。
- 维护：GDLTDD 新经验追加进上面那个 canonical 文件（in place），不另造平行版本。

## 4. 与其他长期规则的关系

本工作流是 gl-center README「Owner standing rules for AI developers」六要点的执行展开：
第 1 条（Gleam+BEAM 路线）→ §0；第 2 条（持续学习总结 Gleam/BEAM）→ 知识中心与 skill 维护；
第 3 条（PDCA + 两 skill）→ §1–§3；第 4 条（硬链接）→ §6；第 5/6 条（try_plushie 实验室边界、
发现问题按 PDCA 修正）→ 仅适用于 plushie 相关技术，不把交易/分析纳入借鉴。

## 5. 记忆中的指向（URL）

用户级记忆 `~/.workbuddy/user-96be3382-fb14-490e-a678-7d1784ccb195-personal/MEMORY.md`
与项目记忆均保存本文件 URL，便于跨会话加载：

- 本工作流 WorkBuddy 资料库 URL（跨机器可访问）：`https://www.workbuddy.cn/space/d/4euNHm6siJkJIdsRpM2BWg`
- 本工作流本机 canonical URL：`file:///Users/jk/gits/gl-center/AI-GLEAM-BEAM-WORKFLOW.md`
- GDLTDD skill 文档资料库 URL：`https://www.workbuddy.cn/space/d/8q0gSx7OQ0bHXVxRlL4Iuw`
- GDLTDD skill 文档本机 URL：`file:///Users/jk/gits/gl-center/knowledge/gleam-document-led-tdd.SKILL.md`

注意：资料库是上传时的快照，本地 canonical 才是权威（一处改处处改）；
新经验先改本地 canonical 文件，再视需要重新上传到资料库更新快照。

## 6. 硬链接位置（同一 inode）

Canonical 在 gl-center 根目录；以下为 `ln` 文件级硬链接（无 `-s`），编辑任一处即改同一 inode。
每次新增后用 `stat -f '%N | inode=%i | links=%l'` 核对 inode 与链接数一致。

- `/Users/jk/gits/gl-center/AI-GLEAM-BEAM-WORKFLOW.md`（canonical）
- `~/.workbuddy/skills/gl-center/references/ai-gleam-beam-workflow.md`（AI 加载 gl-center skill 的入口）
- `/Users/jk/gits/hub/tools_ib/glibe/docs/AI-GLEAM-BEAM-WORKFLOW.md`（当前项目 docs）
