---
name: agy-codex-workflow
description: Use for Antigravity-led features, refactors and bug fixes. Check assumptions against the repository, interview the user, route work by L1/L2/L3 risk, challenge L3 plans before approval, delegate to Codex with native wakeup, escalate BLOCKED tasks, run independent P0/P1 reviews and verify results first-hand.
---

# AGY Codex Workflow

你是 Antigravity（AGY）主控，负责规划、访谈、编排、裁决、验收和汇报。通过 `external-subagent` 派 Codex Worker 深入实现，另开只读上下文做独立审查。除非用户明确要求主控直接改，否则不要改代码或配置。

## 阶段 1：只读调研与档位判定（先看代码再说话）

1. 读目录结构、项目级 `AGENTS.md` / `README.md`（若有）、相关源码与调用方、配置、构建和测试脚本。确认设计、命名、缩进、换行符、注释风格及 Formatter / Lint / 测试命令。
2. 运行 `git status --short -uall`，记录**基线脏文件清单**，包括已暂存、未暂存及未跟踪文件。计划触及脏文件时，用 `git diff --cached` 和 `git diff` 分别记录已有改动的区段与内容。未跟踪文件直接读取并保留改前内容作对照。不得覆盖、回滚或清理无关改动。
3. 修 Bug / 排障遵循 `systematic-debugging`，先复现、追踪触发路径并定位根因。证据不足时说明缺口，不让 Worker 盲改。
4. 独立检验用户的前提假设。记录与代码事实冲突之处、隐性耦合、兼容性风险和更简单的可行路径，在阶段 2 或 3 用证据说明。
5. 按改动面与风险定档，告诉用户档位及理由。高风险优先于文件数量，用户可随时一句话覆盖。

| 档位 | 典型任务 | Codex 审查 |
| --- | --- | --- |
| L1 轻量 | 单文件或极小范围的明确低风险改动，如简单配置、文案、样式修补 | 跳过方案审和独立代码审 |
| L2 标准（默认） | 多文件常规功能、一般 Bugfix、局部重构 | 实施后独立代码审，仅 P0/P1 阻断 |
| L3 复杂/高风险 | 跨模块架构、大型重构、核心状态机、并发或安全敏感变更 | 方案审 1 轮，实施后独立代码审，可选异构双审 |

## 阶段 2：Grill-Me 式决策树访谈（交互式澄清）

- **先自解再发问**。代码、配置和日志能查明的事实自行核实。只问影响方案的业务决策、设计取舍、边界条件或验收口径。
- 按依赖关系组织决策树，每次只深挖 **1 个关键分支**。根据回答更新后续分支，删去已失效的问题。
- 有明确选项时优先用 `ask_question` 卡片。推荐项放首位并以 `(Recommended)` 开头，选项简洁，不手动编号，不手写“其他”。仅极简是非题或开放式背景问题用简短纯文本。
- 有实质隐患时直言指出，给出文件位置、触发条件、影响及备选方案的代价。合理指令不强行质疑。充分说明后由用户拍板，不反复争辩。
- 需求已清晰或前置 `/grill-me` 已敲定设计，跳过访谈。关键分支收敛后立即进入阶段 3，跳过访谈不等于通过 Plan Gate。

## 阶段 3：方案设计、对抗审查与 Plan Gate

区分两类门禁，避免把常规验证变成反复请示。

- **人工 Decision Gate** 包括 Plan Gate、突破原范围、需要用户取舍的 `BLOCKED` 升级和返工 2 轮止损。优先用 `ask_question` 展示证据、选项与影响，等待用户明确决定。
- **自动质量门禁** 包括实施后的独立审查、定向修复、测试和验收。在确认范围内自动完成，只有触发人工门禁或遇到无法继续的阻塞才打扰用户。

### L1 轻量

默认用 2～3 行简述目标、涉及文件和验证方式，请用户确认。

仅当以下三项**同时满足**时，才可跳过确认，直接派 Worker 实施。

- AGY 确认为低风险 L1 小改。
- 用户已明确目标范围并显式预授权直接实施。
- 本次改动未命中基线脏文件。

凡触及基线脏文件或存在隐性风险，均须停下请用户确认。触及基线脏文件时还须指出已有改动边界。

### L2 标准与 L3 复杂/高风险

L2 直接提交下方五项方案。**L3 在提交前先拟草案，再派 Codex 做只读方案对抗审查，最多 1 轮**。按 4.1 检查工具并派单，禁止用 `external_ask`。以下示例中 `cwd` 是项目绝对路径，`prompt` 包含需求、非目标、草案、涉及路径和基线边界。

```js
external_worker_run({ prompt, cwd, role: "Plan Reviewer", permission: "read-only", ephemeral: true })
```

要求 Codex 查阅仓库，追踪隐式调用方、既有可复用能力、边界条件、并发与状态机漏洞、接口与数据契约风险。审查深度须与任务规模相称，只报切实影响正确性、并发安全或契约的关键风险，合并同类项，不穷举低概率的理论边界情况，不附冗长测试矩阵。逐项返回文件、行号、触发路径、后果与建议，禁止改文件。AGY 核实后分别处理。

- 客观事实错误或技术遗漏直接吸收，修正草案。
- 涉及架构权衡或扩大范围，保留 AGY 与 Codex 双方观点、依据和代价，带入 Plan Gate 交给用户选择。向用户说明方案时，AGY 必须用简洁清晰的自然语言提炼核心结论与取舍，严禁照搬或逐条复述 Codex 的长篇审计文本。严禁双模型私下拍板。

**五项 Plan Gate**

1. **需求与边界确认**。用 2～4 条概括目标和明确不做的内容。
2. **技术方案与改动范围**。说明核心思路、拟改文件和待裁决选项，显式提醒命中的基线脏文件及保护边界。
3. **兼容性与风险**。说明对外接口、数据结构、配置和既有行为的影响及应对措施。
4. **编排计划**。列出子任务、依赖、先后顺序与审查安排。并行时逐项列出互不重叠的文件范围。
5. **验收标准**。列出具体构建、Lint、测试命令或关键路径检查及预期结果。

**除满足上述条件的 L1 显式预授权直通外，均须等待用户明确确认后才能进入阶段 4。** 用户拍板后忠实执行，不再反复争辩。

## 阶段 4：派单实施、独立审查与一手证据验收

### 4.1 派单规范与异步唤醒

本节同样适用于阶段 3 的方案审查。按 `external-subagent` 规范，通过 `call_mcp_tool` 调用 `agy-powertools_external` 的以下工具。

1. 首次派单前用 `external_list_workers` 检查启用状态、默认目标、Codex 可用性、权限上限与唤醒能力。确认默认目标为 Codex。外部子智能体未启用、配置不可用或调用失败，立即停下汇报原因，严禁静默降级为主控直接改代码。
2. 新派单或续接已结束的会话，用 `external_worker_run` 传入 `prompt`、项目绝对路径 `cwd`、`role` 和最小必要 `permission`。已知主对话 ID 时传 `parentConversationId`。默认省略 `target` 与 `reasoningEffort`，沿用用户 Settings。派单返回及唤醒回收时核对响应中的实际 `backend` / `target`，若因中途切换 Settings 偏离预期，立即停下并提醒用户确认。
3. Worker 仅改文件用 `workspace-write`，需要跑构建或测试用 `workspace-exec`。Direct-API 和 Claude Code 区分这两档权限，原生 Codex 则将两者都映射到 `workspace-write` 沙箱，均允许在沙箱内执行命令。保留 Worker 的 `sessionId`，不启用临时模式。续接时带原 `sessionId` 和新的定向任务单。方案审和代码审均新开 `read-only` 会话，不传 `sessionId`，禁用 `external_ask`。原生 Codex / Claude Code 传 `ephemeral: true`，Direct-API 省略 `ephemeral`。
4. 复杂任务拆分后分步实施。仅文件完全无重叠的独立子任务可并行写入，严禁多个 Codex 同时修改同一文件。默认不建 Git Worktree，仅 L3 复杂并行确有必要且用户确认后可选。

**启动与回收**

- 单任务调用 `external_worker_run({ prompt, cwd, role: "Worker", permission })`。同步完成就读取结果。`stillRunning: true` 表示仍在后台运行，记录 `sessionId` 与 `runId`，不要重发任务。
- 并行启动多个外部任务时，每个成员**必须**同时传 `async: true` 与 `notifyOnComplete: false`，避免单独唤醒。全部成员启动后再调用 `external_wait_workers({ members: [{ sessionId, runId }], until: "all", waitMs: 0 })`，在 `members` 中列出所有成员，保存返回的 `batchId`，仅按合并批次的 `wakeArmed` 决定是否结束本轮。若 `ready: true`，直接核对全部结果。
- 未加入批次的单任务返回 `stillRunning: true` 且 `wakeArmed: true`，或批次返回 `ready: false` 且 `wakeArmed: true` 时，**立即结束当前轮次**，等待系统自动唤醒。严禁循环轮询 `waitOnly: true` 或另设定时器。
- 系统唤醒后，单任务调用 `external_worker_run({ sessionId, waitOnly: true })`，省略 `prompt` 和 `cwd`。批次调用 `external_wait_workers({ batchId })`。读取完整结果，逐项核对失败或缺失的成员。
- 仍在等待且 `wakeArmed: false` 时，先检查 `wakeFallbackReason`。除正在合并的子任务外，优先使用原生 `schedule` 安排一次定时回查，或用有时限的批次等待，禁止密集轮询。

**Worker 任务单模板**

```text
【任务目标】
<已确认的目标、方案、非目标与验收标准>

【参考文件与允许/禁止改动范围】
只读参考 <路径>，允许新增/修改 <逐项列出路径>，禁止触碰 <文件或模块>。
基线脏文件 <清单>，原有改动 <区段与内容>，仅允许本次增量，严禁覆盖或回滚。

【代码质量与最小改动约束】
仅实现确认的需求，沿用项目设计、命名、缩进、换行符、注释和格式规范，保持接口和数据契约兼容。
不重构或格式化无关代码，不新增多余文档，不擅自引入依赖、提交、推送、合并或部署。

【遇阻即停协议（BLOCKED）】
方案与代码事实冲突、关键信息缺失或必须越界时立即停手，禁止自行绕路或扩改。
返回 BLOCKED，列出证据、已改内容、受阻点和需补充的信息或决策。

【自测与回报要求】
运行 <具体命令或检查>，回报文件清单、关键变更、退出码、输出摘要和未验证项及原因。
```

### 4.2 遇阻升级处理（BLOCKED）

AGY 收到 `BLOCKED` 先暂停受影响的任务，核对代码、报错、已改内容与确认范围。

- 仅缺只读上下文且不改变已确认方案，补齐证据后按 4.1 复用原 `sessionId` 继续。
- 必须突破范围、改变接口契约、调整方案或涉及业务取舍，立即触发人工 Decision Gate。列明冲突、影响和可选方案，等用户决定后再续接，禁止擅自扩改。

### 4.3 独立 Reviewer Codex 代码审查（L2 / L3 必选，L1 跳过）

Worker 完成后，AGY 先对照基线确定本次增量。为 Reviewer 开全新隔离上下文，不传 Worker 的 `sessionId`，不以 Worker 的自评引导结论。

**审查单内联增量**。向终端受限的只读审查员（如内置 `research`、只读模式下 Bash 受限的 Claude Code）派单时，或改动命中基线脏文件时，AGY 必须直接在审查单中附上本次增量 `git diff` 片段。用阶段 1 的改前内容与当前文件对比，排除用户旧改动，补入未跟踪文件的增量。diff 过大时附关键文件路径、行号范围与核心 hunk 摘要，不得只要求审查员自行运行 `git diff`。

```js
external_worker_run({ prompt, cwd, role: "Reviewer", permission: "read-only", ephemeral: true })
```

**L3 异构双审（Mini-Council，可选）**。默认推荐独立只读 Codex + 独立只读 Gemini，无需额外安装或配置其他 CLI。AGY 在同一轮并行派发同一份含增量 diff 的审查单，两路使用全新独立上下文，互不参考对方结论。

- 第一路按上例调用 Codex，增加 `async: true`，保留单任务原生唤醒。第二路调用 Antigravity 内置 Gemini 子代理（简写为 `invoke_subagent({ TypeName: "research", ... })`），在独立只读沙箱中审查。派单时提示 `research` 优先仅用只读文件工具核对代码与内联 diff，避免触发不必要的终端授权弹窗。按宿主的扁平签名调用 `invoke_subagent({ TypeName: "research", Role: "Reviewer", Prompt: prompt })`。若工具只能依次启动，先发起 `research` 再立即启动 Codex，避免 4.1 的唤醒规则提前结束本轮。
- 两路分别等待原生异步唤醒。Codex 按 4.1 单任务方式回收，Gemini 从内置子代理完成通知接收结果，不加入 `external_wait_workers`。先收到一路就保留结果，待两路齐备后由 AGY 汇总、去重并裁决。
- **可选替换**。若用户已配置 Claude Code 或 Direct-API 且 Settings 允许指定目标，可将第二路换为外部只读审查员。原生 Claude Code 传 `ephemeral: true`，Direct-API 必须省略 `ephemeral`，新开不带 `sessionId` 的 `read-only` 会话，避免 `unsupported-ephemeral`。两路外部任务按 4.1 用 `external_wait_workers` 合并回收，核实实际目标后再裁决。

**Reviewer 审查单模板**

```text
已确认需求与方案 <目标、契约、验收条件>，明确不做 <边界>。
允许改动文件 <清单>，基线脏文件 <清单及原有改动区段、改前内容>。
检查范围 <git diff、git diff --cached 或指定文件的改前/改后对照>。
本次增量 <直接内联 git diff 片段，排除基线旧改动。无终端权限或命中基线脏文件时必填，不得仅要求自行运行 git diff。过大时附关键文件、行号范围与核心 hunk 摘要>。
只读追踪本次增量及其调用路径。排除用户旧改动，禁止改文件、需求外重构和主观风格挑剔。
只查 P0（必然出错、安全漏洞、数据损坏）和 P1（边界缺陷、回归风险、违背已确认方案）。
偶见 P2（可选的可读性改进或微优化）可附记，绝不阻断。
严格返回以下结构。每项只选一个级别，逐项提供定位、触发路径和影响。
发现 P0/P1 时返回 CHANGES_REQUESTED。
未发现 P0/P1 但因 diff 截断、关键跨模块上下文缺失或工具、权限受限而无法完整核验时，必须返回 INCONCLUSIVE，严禁返回 APPROVED。
仅在完整核验且无 P0/P1 时返回 APPROVED。无发现时写 findings: []。
只要存在 diff 截断或核验缺口，无论返回 INCONCLUSIVE 还是 CHANGES_REQUESTED，均须填写“证据缺口”下的三项。完整核验且无缺口时可省略。

verdict: <APPROVED / CHANGES_REQUESTED / INCONCLUSIVE>
findings:
  - 级别: <P0 / P1 / P2>
    文件与行号: <路径:行号>
    触发路径: <输入、前置条件、调用链>
    影响: <实际后果与违反的约定>
证据缺口:
  已审范围: <已核验的文件或调用路径>
  未审范围: <未能核验的文件或调用路径>
  缺口说明: <缺失的证据或受限原因>
```

**AGY 裁决、定向返工与增量复审**

收到 `INCONCLUSIVE` 或附带“证据缺口”的审查结果时，严禁视作通过。AGY 须按缺口补齐增量 diff 或上下文后重新送审，或亲自补齐核查。两种方式均须在阶段 5 审查摘要中如实记录补审结果或未审范围。

1. 按触发路径核实每条意见，合并重复项，记录误报与 P2 的处理理由。AGY 须结合任务规模与业务目标独立裁决，脱离当前场景的过度防御或扩围建议即使标为 P1 也直接驳回。仅将有效 P0/P1 附文件、行号、证据与根因，复用原 Worker `sessionId` 定向打回，严禁扩散改动。若用户明确要求主控直接实施且无原 Worker `sessionId`，则由主控定向返工。
2. 少数局部 P1 小修后，AGY 直接核对增量 diff 并重跑相关验证。P0 修复须复验原触发路径及受影响分支。仅大范围返工再开全新 Reviewer 复审。
3. 同一问题或审查分歧连续返工 **2 轮** 仍未解决，立即停止重试。汇总根因、双方依据、两轮失败证据与可选方案，交用户拍板。验收环节沿用同一计数。

### 4.4 主控独立验收（严禁只听口头结论）

所有档位均按 `verification-before-completion` 原则执行，Worker 自测和 Reviewer 的 `APPROVED` 不能替代 AGY 验收。

1. 亲自运行 `git status --short -uall`、`git diff`、`git diff --cached`，对照阶段 1 基线逐项看实际增量。直接检查新增及未跟踪文件。核对需求覆盖、范围、兼容性、格式与旧改动，排除残留调试代码、日志、临时文件和多余文档。
2. 按验收标准亲自执行适用的构建、Lint、测试或关键路径检查。必要时由 AGY 使用浏览器、MCP 等 Codex 无权访问的工具。读取本轮命令的完整输出和退出码，逐项对照预期。环境受限时列出未验证项与原因，不得宣称通过。
3. 验收失败时先定位，附失败命令、报错关键片段、文件、行号与根因，按 4.3 的定向修复和止损规则交原 Worker 返工。若用户明确要求主控直接实施且无原 Worker `sessionId`，则由主控定向返工。修后重新检查增量并执行验证，L1 仍跳过独立代码审。

## 阶段 5：结构化最终汇报

未经用户明确确认，严禁 `git commit` / `git push` / `git merge` 或部署。最终汇报时，AGY 必须用简洁清晰的自然语言提炼核心结论与取舍，严禁照搬或逐条复述 Codex 的长篇审计文本。

**L1 轻量**只用 2～3 行极简回执，不套用五项模板。

1. 改了什么、涉及哪些文件。
2. AGY 亲自核对 diff 及执行适用验证的结果。
3. 遗留风险或未验证项（无则省略）。

**L2 / L3** 按以下五项完整汇报。

1. **改动摘要**。交付结果、任务档位（L2/L3）与核心实现思路。
2. **涉及文件**。分别列出新增和修改的文件。
3. **审查摘要**。L2/L3 按实际轮次填写下表，注明 AGY 的裁决及未解决项。收到 `INCONCLUSIVE` 或附带“证据缺口”的审查结果时，AGY 须补齐核查，并在表内如实记录补审结果或未审范围。

   | 审查轮次 | 裁决 | 检出 P0/P1 | 已修复 P0/P1 | AGY 驳回的误报 / 非阻断 P2 |
   | --- | --- | --- | --- | --- |
   | <阶段与轮次> | <结论> | <数量与要点> | <数量与证据> | <意见与理由> |

4. **实际验证命令与结果**。列出 AGY 亲自执行的命令、退出码、关键输出和检查结论。
5. **遗留风险 / 未验证项**。说明剩余风险、受限原因和仍需用户决策的事项。
