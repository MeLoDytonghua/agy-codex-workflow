# AGY Codex Workflow

**AGY Codex Workflow** 是 Antigravity（AGY）与 OpenAI Codex 的双核协作工作流插件。AGY 读代码、访谈和设计方案，你决定关键取舍。方案确认后，Codex 负责实现，独立的 Codex 会话负责只读审查，AGY 亲自验证并汇报结果。

插件通过[全局规则](rules/AGENTS.md)和[编排技能](skills/agy-codex-workflow/SKILL.md)约定工作方式。`README.md` 仅供人阅读，不会随插件自动加载到 Agent 上下文，常驻 Token 开销为零。

## 谁负责什么

| 角色 | 职责 | 交付内容 |
| --- | --- | --- |
| AGY 主控 | 只读调研、决策树访谈、定档、方案设计、派单、裁决与验收 | 供你确认的方案、审查摘要和亲自执行的验证结果 |
| Codex Worker | 在批准的文件范围内实现、调试、自测和定向修复 | 实际改动、命令结果，或说明受阻原因的 `BLOCKED` 报告 |
| Codex Reviewer | 用全新只读会话核验 L3 方案或审查本次代码增量 | 方案风险，或带文件、行号、触发路径和影响的分级意见 |
| Gemini Reviewer | L3 双审时通过 Antigravity 内置 `research` 子代理独立只读审查 | 供 AGY 交叉核实的第二份审查意见 |

```text
AGY 读代码、记录已有改动、定档
  ↓
按需访谈 → 拟定方案 → 仅 L3 先做 1 轮只读方案审查
  ↓
用户确认方案（Plan Gate）
  ↓
Codex Worker 实现与自测 ── BLOCKED → AGY 查证，必要时交用户决策
  ↓
L2 / L3 独立代码审查 → AGY 裁决 → 有效 P0/P1 交原 Worker 修复
  ↓
AGY 核对实际差异、运行验证、汇报结果与未验证项
```

### 按风险选档

| 档位 | 适合的任务 | 用户确认前 | 实施后 |
| --- | --- | --- | --- |
| L1 轻量 | 文案、样式、简单配置等小改 | 简述目标、文件和验证方式 | AGY 直接验收，跳过独立代码审 |
| L2 标准（默认） | 多文件功能、一般缺陷、局部重构 | 确认边界、方案与范围、风险、编排、验收标准 | 独立代码审 + AGY 验收 |
| L3 复杂/高风险 | 跨模块架构、并发、核心状态机、安全敏感变更 | Codex 先审方案，再提交五项方案及分歧 | 独立代码审，可选 Codex + Gemini 并行双审，AGY 验收 |

改动一个文件也可能影响整个状态机。AGY 会解释定档依据，你可以随时说“改按 L3 执行”。默认均等你明确确认方案后再实施。L1 小改在用户显式预授权且不触及已有未提交改动时可直接执行，完成后给出极简回执。

## 关键机制

- **防盲从与按需访谈**。AGY 先从仓库查证，只有影响决策的疑点才逐个问。发现隐性耦合或更简洁的实现时，给出证据和取舍。指令合理就直接推进，你拍板后不反复争辩。
- **L3 方案对抗审查**。Codex 只读追踪隐式调用方、复用点、边界条件与契约风险。AGY 修正事实遗漏，保留涉及架构或扩围的不同意见交你决定。
- **Worker 遇阻即停**。代码事实与方案冲突、关键信息缺失或必须越界时，Worker 返回 `BLOCKED`。AGY 可补充已查明的上下文并续接原会话，涉及改接口、扩范围或业务取舍时先征求你的决定。
- **独立只读审查**。Reviewer 对照改前基线，只审本次增量。AGY 核实结论，只打回有效 P0（必然出错、安全漏洞、数据损坏）和 P1（边界缺陷、回归、偏离方案）。P2 建议不阻断。遇到 `INCONCLUSIVE`，AGY 须补审或亲自核查。同一问题或分歧返工两轮仍未解决就停下汇报。
- **L3 异构双审**。AGY 在审查单中附上本次增量 diff，默认由 Codex 和内置 Gemini（`research`）并行独立只读审查，无需额外安装 CLI。已配置 Claude Code 等外部模型时，可按需替换第二路。
- **零轮询原生唤醒**。系统确认已安排唤醒后，AGY 结束当前轮次，等通知再收结果。文件互不重叠的独立实现任务可合并为一次唤醒。原生唤醒不可用时优先用 `schedule` 定时回查。
- **一手证据验收**。AGY 对照已有改动核查 diff，亲自运行构建、Lint、测试或关键路径检查，报告命令、结果和未验证原因。未经明确确认，不提交、推送、合并或部署。

### 审查摘要示例

下面是一份 L2 分页修复的示例。Reviewer 报告问题后，AGY 根据触发路径裁决。局部小修可由 AGY 直接复验。

| 审查轮次 | 裁决 | 检出 P0/P1 | 已修复 P0/P1 | AGY 驳回的误报 / 非阻断 P2 |
| --- | --- | --- | --- | --- |
| 第 1 轮独立审查 | `CHANGES_REQUESTED` | 0 / 1，空页仍请求下一页 | 0 / 0 | P2 局部变量改名，未采纳 |
| AGY 增量复验 | 通过 | 无新增 | 0 / 1，空页和末页用例通过 | 无 |

## 安装

### 前置条件

- 已安装 Antigravity 和 Git。
- 已安装 `agy-powertools`，在 Settings 中启用外部子智能体（`externalSubagents`），将默认目标设为本地 Codex。
- 外部子智能体的权限上限（`externalPermission`）默认为 `read-only`，Worker 无法修改文件。仅需改文件时设为 `workspace-write`，需执行构建或测试时设为 `workspace-exec`。Direct-API 和 Claude Code 区分这两档权限，原生 Codex 则将两者都映射到 `workspace-write` 沙箱，均允许在沙箱内执行命令。
- 本机已安装并登录 OpenAI Codex CLI，可在终端运行 `codex --version` 和 `codex login status` 检查。

### 克隆插件

如果目标目录已有内容，请先检查本地改动，避免覆盖。

**macOS / Linux** 安装到 `~/.gemini/config/plugins/agy-codex-workflow`。

```bash
git clone "https://github.com/MeLoDytonghua/agy-codex-workflow.git" "$HOME/.gemini/config/plugins/agy-codex-workflow"
```

**Windows PowerShell** 安装到 `%USERPROFILE%\.gemini\config\plugins\agy-codex-workflow`。

```powershell
git clone "https://github.com/MeLoDytonghua/agy-codex-workflow.git" "$env:USERPROFILE\.gemini\config\plugins\agy-codex-workflow"
```

重新打开 Antigravity，在插件列表中确认 **AGY Codex Workflow** 已启用。在目标项目里新建对话，使用下方提示开始。若外部子智能体不可用，AGY 会停下并报告原因。

## 使用示例

- **L1** “按 agy-codex-workflow 把设置页的‘提交’改为‘保存’，只改中文文案。”
- **L2** “列表加载到空页后还在请求。按 agy-codex-workflow 先复现并给出方案，确认后派 Codex 修复，独立审查并跑回归测试。”
- **L3** “按 agy-codex-workflow 把串行任务队列改为并发执行，保留取消语义。先让 Codex 查状态机和隐式调用方，把有争议的取舍列给我。”

## 插件目录

```text
agy-codex-workflow/
├── plugin.json                         插件清单与提示词
├── assets/logo.svg                     插件图标
├── rules/AGENTS.md                     全局工程规则
├── skills/agy-codex-workflow/SKILL.md  五阶段编排流程与派单模板
├── README.md
├── LICENSE
└── .gitignore
```

## 许可证

[MIT License](LICENSE) · Copyright (c) 2026 MeLoDytonghua
