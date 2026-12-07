# WorkBuddy 自身对「agent / 自我改进 / 编程助手」这类东西的支持 —— measured (2026-11-21)

Canonical name: `/Users/jk/gits/gl-center/knowledge/workbuddy-agent-capabilities-measured.md`.
Single-file hard-link discipline (README §1/§2/§5): no symlink, edit in place only.

**Question investigated** (owner, 2026-11-21): *"可否研究你当前使用的Workbuddy，对这类东西有没有直接间接的支持能力？"*
"这类东西" here = the class just evaluated in `fabric-agent-runtime-measured.md`:
an LLM-agent runtime / self-improvement loop / programming assistant with tools,
memory, policy gating, persistence and parallelism. If the owner meant a narrower
class, re-scope this document rather than generalising it.

Evidence tags: `[官方文档]` = verbatim from workbuddy.cn/docs; `[本机实证]` = file
or tool state read on this machine; `[推断]` = my inference, not a conclusion.

---

## 0. What "WorkBuddy" is, from first-party docs `[官方文档]`

`https://www.workbuddy.cn/docs/workbuddy/Overview`:
> "WorkBuddy 是腾讯出品的全场景 AI 工作台。您可以使用自然语言描述需求，由 WorkBuddy 自主规划和执行任务，并交付文档、表格、PPT 等可直接使用的完整成果。"

> "专业任务：使用专家和技能复用专业知识与工作方法，完成分析、创作、处理等任务。服务协作：通过连接器接入第三方服务，让 WorkBuddy 访问外部数据并执行相关操作。"

Doc sitemap actually used (not a guessed URL):
`https://www.workbuddy.cn/docs/sitemap.xml` → `sitemap-workbuddy-workbuddy.xml`,
which lists the `Memory`, `MCP-Guide`, `Skills-Market`, `Automation-Guide`,
`CloudAgent`, `Worktree-Task`, `Permission-Modes`, `Expert-Center`,
`Connector`, `self-improvement` pages cited below.

---

## 1. Direct support — built into WorkBuddy itself

### 1.1 Memory / self-improvement — YES, as a product feature `[官方文档]`

`.../Function-Description/Memory`:
> "**记忆**功能从您的会话历史中提取具有参考价值的个人信息（事实信息、偏好习惯、人物关系、近期跟进事项等）形成「记忆数据」并定期更新。后续对话或任务执行时，会将与当前请求相关的记忆作为背景信息一并参考。"
> "提取频率：每晚整理当天会话，仅您本人可见。"
> "使用方式：1. 注入系统提示词作为上下文 2. 支持对会话历史的检索（如「上周做过什么」「之前聊过的 XX」）"
> "用户控制：支持新增、删除、更正记忆条目；可随时关闭功能；亦支持从其他 AI 导入记忆。"
> "记忆功能不涉及积分消耗：记忆提取由 WorkBuddy 自费完成。"

`.../Zero-Cost-Skill-Top-10/self-improvement`:
> "`self-improvement` 用于让 `WorkBuddy` 记录经验、偏好与修正结果，并在后续相似任务中优先参考这些历史信息。"
> "安装后通常无需频繁手动调用，`WorkBuddy` 会在合适的场景中自动利用沉淀下来的经验。"

**This is the direct ancestor of this project's main line** `[本机实证]`: the owner
ruled the try_plushie origin was WorkBuddy's "自我改进智能体 / Memory 提炼"
feature (recorded in `try_plushie/plushie-architecture.md` §0.0 and this repo's
README). So the capability is not hypothetical — the lab forked from it.

**Caveat — do not overclaim** `[本机实证]`: the locally installed skill
`~/.workbuddy/skills/self-improving-agent/SKILL.md` is a **template shell**, not a
working engine. Its own last line says:
> "本技能由规划规格 README 自动落地生成，操作细节（具体 API/CLI/连接）应在接入真实运行时补全。"

The automatic extraction is the **server-side Memory feature**, opaque to the
agent; the local skill only declares triggers and safety rules. Two different
things with similar names — conflating them is an error.

### 1.2 Skills — YES, first-class and user-extensible `[官方文档] + [本机实证]`

`.../Function-Description/Skills-Market`:
> "技能（Skill）用于扩展 WorkBuddy 的能力，通过封装脚本与工作流，帮助你完成发送邮件、读写文件、查询信息等特定任务"
> "**创建技能**：在技能板块中，点击**添加技能** > **创建技能**，输入任务描述，WorkBuddy将自动创建相关技能。"
> "**上传技能** ... 选中本地技能包即可完成导入。"

`[本机实证]` `~/.workbuddy/skills/` contains user-created skills including
`self-improving-agent`, `gleam-document-led-tdd`, `gl-center`, `glib-development`,
`code-review-and-quality`; a local `gleam-lsp@local` plugin is registered in
`~/.workbuddy/plugins/installed_plugins.json`. That is direct, already-used
support for capturing a Gleam workflow as an invocable skill.

### 1.3 MCP — YES, user-level and project-level `[官方文档] + [本机实证]`

`.../Function-Description/MCP-Guide`:
> "MCP（Model Context Protocol，模型上下文协议）用于将外部工具和服务接入 WorkBuddy，让 AI 获得发送通知、连接业务系统、访问数据源等扩展能力。"
> "**用户级** 配置一次，所有项目复用 `~/.workbuddy/mcp.json`；**项目级** 仅当前项目生效 `<项目目录>/.workbuddy/mcp.json`"
> "配置完成后，用自然语言描述需求即可，WorkBuddy 会自动调用对应的 MCP Server。"

`[本机实证]` that exact file exists; it currently holds one **disabled**
`lighthouse-ops` streamableHttp server, and `~/.workbuddy/mcp-tool-list.json`
(84,932 bytes) records registered MCP tools. Capability present, currently
barely configured.

### 1.4 Policy gate / approval / snapshot — YES, but UI-configured, not programmable `[官方文档]`

`.../Function-Description/Permission-Modes`:
> "WorkBuddy 提供**默认权限**和**完全访问权限**两种权限模式。"
> "**文件安全** 按文件路径配置三态规则，读取 / 写入 / 删除可分别设为允许、询问或拒绝。**命令安全** 按命令前缀配置允许、询问或禁止规则。**网络安全** 按域名 / URL 配置网络访问规则"
> "**工具管控** 管理 Agent 可调用的产品工具和 MCP，支持按工具、MCP 服务及工具粒度启用或禁用，禁用后执行前拦截"
> "**自动备份** 在**沙箱安全**中开启**自动备份**后，Agent 修改已有文件前会自动生成一份快照"
> "**审计中心** 记录拦截 / 放行日志，支持导出日志与清空记录。"

This is the nearest WorkBuddy analogue of Fabric's *explicit policy gate* and
*run snapshot*. Difference is categorical: here the rules are client settings,
not values you construct and pass to a runtime in Gleam code.

### 1.5 Scheduling / unattended agents — YES `[官方文档]`

`.../Function-Description/Automation-Guide`:
> "定时任务保存任务名称、提示词、执行时间、工作空间、权限等配置，到达执行时间后以您当前的登录身份自动发起任务"
> "**重复** 执行频率，可选间隔、单次、每天、每周、每双周、每月、每年"
> "配置项 ... **模型、专家、技能、连接器** ... 点击 **+** 可添加专家、技能和连接器。"
> "任务仅在设定的时间规则触发时执行，受任务频率、最大执行时长与系统并发控制限制。"
> "云端沙箱无法访问本机文件，请勿在提示词中引用本地文件路径。"

### 1.6 Concurrency / isolation — YES, two forms `[官方文档]`

`.../Function-Description/Worktree-Task`:
> "**Worktree Task** 利用 Git worktree 的原生能力，为每个并行任务提供完全隔离的工作目录"
> "在 `~/WorkBuddy/Worktrees` 目录下创建独立的 worktree 工作目录"
> "达到 50 个：勾选 Worktree 后弹出「任务工作区已达上限」清理确认弹窗"

`.../Function-Description/CloudAgent` is the closest thing to a full agent
platform:
> "**企业智能体** 是一个云端 AI Agent 运行平台，为开发者提供完整的 Agent 生命周期管理能力"
> "**创建和管理 Agent 运行环境 (Runtime)：** 每个 Runtime 是一个独立的云端沙箱实例，包含完整的文件系统和终端环境。"
> "**管理版本和快照：** 创建 Checkpoint 和 Version，支持随时回滚到历史状态。"
> "能力配置: `rules` / `skills` / `plugins` / `mcp` / `subagents`"
> "通过 ACP 协议、SSE协议发送指令，接收 Agent 的流式输出和工具调用结果。"

Requires an enterprise seat; not the same as a library in a Gleam program.

### 1.7 What this very session can actually call `[本机实证]`

The running agent has file read/write/edit, shell, web fetch/search, task
management, skill loading, sub-agents, MCP-backed tools, automations, mail,
knowledge-base and file/URL presentation tools. So items 1.2–1.6 are not just
documented — several are exercised in this session.

---

## 2. Indirect support — how WorkBuddy can host the *same kind* of work

All graded `[推断]` where the link is my composition, not a documented promise:

1. **Gleam method as a skill** — already done: `gleam-document-led-tdd` encodes
   doc-first skeleton → compiler-as-probe → RED/GREEN, with measured evidence in
   the skill body. A new Gleam workflow is another `SKILL.md`, no framework code.
2. **External agent runtime as a tool provider** — a Fabric-based program could
   be wrapped as an MCP server and then invoked from a WorkBuddy task. MCP is
   documented as "将文件读写、接口调用、消息发送等能力暴露给模型"; nothing in the
   docs promises a Fabric bridge, so this remains a design option, not a fact.
3. **Periodic memory/knowledge write-back** — an automation with prompt +
   workspace + skill can re-run a "read repos → append memory → link into
   gl-center" loop on a schedule; the automation config explicitly accepts
   skills, connectors and a workspace.
4. **Parallel isolated experiments** — Worktree Tasks for concurrent Gleam
   branches; `N` independent agents, file system isolated, no cross-pollution.
5. **Multi-agent composition** — CloudAgent Manifest declares `subagents`,
   `skills`, `mcp`, `rules`; an enterprise-seat route to declarative agents.

---

## 3. What WorkBuddy does NOT provide (the honest boundary)

| Fabric 0.5.0 capability `[官方文档 of fabric]` | WorkBuddy equivalent |
|---|---|
| `gleam add fabric` — a dependency callable from *your* Gleam program | **No.** WorkBuddy is an application/platform, not a package. `[官方文档 + 推断]` |
| typed tools + typed final answers declared in Gleam types | MCP tools exist, but their schemas are not your program's Gleam types |
| explicit policy gate as a runtime value, approval/rejection/cancellation in code | permission rules + tool gating exist, configured in UI, not constructed in code |
| supervised run store, reopen/recover after process loss | CloudAgent Session/Runtime + Checkpoint/Version, but cloud-platform scoped |
| pure controller + OTP runner with cancellation in your BEAM app | no API to embed the WorkBuddy loop into your BEAM supervision tree |

Also: the locally installed `self-improving-agent` skill is a generated shell
(§1.1), and the configured MCP server is disabled (§1.3). "Capability available"
must not be reported as "capability in use".

---

## 4. Verdict (graded)

- **For "does my working environment itself have agent / memory / self-improvement /
  tool-calling / parallel-task support?" — YES, directly, and much of it already
  in use** `[官方文档 + 本机实证]`. This line is the project's origin and is the
  one to keep沉淀 into WorkBuddy Memory and gl-center.
- **For "can WorkBuddy replace a programmable Gleam agent runtime like Fabric
  inside a Gleam program?" — NO** `[推断, high confidence]`: different category.
- **Best composition** `[推断]`: WorkBuddy as the outer orchestrator and durable
  memory/workflow layer (skill + automation + MCP + worktree); Fabric as the
  inner programmable agent logic when the logic must live in Gleam/BEAM code.
  Do not merge the two into one claim.

## 5. Sources opened for this document

Official docs (all fetched 2026-11-21):
`Overview`, `Create-Task`, `Memory`, `MCP-Guide`, `Skills-Market`,
`self-improvement`, `Automation-Guide`, `CloudAgent`, `Worktree-Task`,
`Permission-Modes`, `/docs/sitemap.xml`, `/docs/sitemap-workbuddy-workbuddy.xml`.
Local files: `~/.workbuddy/mcp.json`, `~/.workbuddy/plugins/installed_plugins.json`,
`~/.workbuddy/skills/self-improving-agent/SKILL.md` (+ `references/setup.md`),
`~/.workbuddy/skills/gleam-document-led-tdd/SKILL.md`.
Companion doc: `fabric-agent-runtime-measured.md` (same shelf).
