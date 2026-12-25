# AGY Codex Workflow

**AGY Codex Workflow** 是 Antigravity（AGY）与 OpenAI Codex 的双核协作工作流插件。AGY 规划和验收，Codex 实现，你决定关键取舍。

插件通过[全局规则](rules/AGENTS.md)和[编排技能](skills/agy-codex-workflow/SKILL.md)约定工作方式。`README.md` 仅供人阅读，不随插件自动加载。

## 谁负责什么

| 角色 | 职责 | 交付内容 |
| --- | --- | --- |
| AGY 主控 | 调研、定档、设计方案、派单、裁决与验收 | 方案、审查摘要和一手验证结果 |
| Codex Worker | 在批准范围内实现、自测和定向修复 | 改动与自测结果，或 `BLOCKED` 报告 |
| Codex Reviewer | 新开只读会话审查 L3 方案或代码增量 | 方案风险，或附定位和触发路径的分级意见 |
| Gemini Reviewer | L3 双审时通过内置 `research` 独立只读审查 | 供交叉核实的第二份意见 |

```text
AGY 读代码、记录已有改动、定档
  ↓
按需访谈 → 拟定方案 → L3 先用大白话确认方向 → 用户点头后派 Codex 查技术坑（默认 1 轮，大改方向最多补 1 轮）
  ↓
用户确认方案（Plan Gate，仅 L1 可按条件直通）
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
| L2 标准（默认） | 多文件功能、一般缺陷、局部重构 | 说明方案、改动边界、风险和验收方式 | 独立代码审 + AGY 验收 |
| L3 复杂/高风险 | 跨模块架构、并发、核心状态机、安全敏感变更 | 先用几句大白话对方向，点头后再由 Codex 审技术细节，最后提炼终版与取舍确认 | 独立代码审，可选 Codex + Gemini 并行双审，AGY 验收 |

改一个文件也可能影响整个状态机。AGY 会解释定档依据，你随时可以改档。**动手前须经你明确确认**。唯一例外是目标和范围明确的低风险 L1 小改，且你已显式预授权，改动不涉及基线脏文件（含未跟踪文件），也未发现隐性风险。

方案和汇报按复杂度自然组织，不固定行数、标题或表格。动手前说清范围、取舍和验收方式，完成后说明改动、审查裁决、验证结果与遗留风险。

## 关键机制

- **降低常驻 token 开销**。全局规则只留硬约束，技能名称和简介用于识别任务，编排细则按需加载。
- **防盲从与按需访谈**。AGY 先查仓库，只问影响决策的问题。有风险就说明证据和代价，你拍板后不反复争辩。跳过访谈仍须遵守确认规则。
- **L3 方案对抗审查**。先经你确认大方向后，再派 Codex 查隐式调用方、边界和契约风险，方案确认不以 `APPROVED` 为前提。AGY 消化意见、修正事实错误，用大白话讲清架构或扩围的取舍，交你决定。底层细则留给附录或派单。
- **Worker 自主排障**。构建或测试失败时，在批准范围和既有契约内查根因、修复并重跑。仅遇方案与事实根本冲突、必须越界或破坏契约、无法推定的业务取舍时返回 `BLOCKED`。AGY 补齐只读信息后可续接原会话，需改方案时先征求你的决定。
- **独立只读审查**。AGY 向 Reviewer 提供目标、边界、验收条件、改前基线和增量 diff，隔离 Worker 的会话、实现过程与自评。遇到 `INCONCLUSIVE` 或证据缺口，须补审或亲自核查。
- **独立裁决**。AGY 只打回有效 P0（必然出错、安全漏洞、数据损坏）和 P1（边界缺陷、回归、偏离方案）。P2 不阻断。同一问题或分歧返工两轮仍未解决，立即交你决定。
- **L3 异构双审**。Codex 和内置 Gemini 并行独立审查同一份增量 diff，无需额外安装 CLI。Settings 允许时可用已配置的外部审查员替换 Gemini。
- **零轮询原生唤醒**。AGY 等通知再收结果。仅文件互不重叠的独立任务可并行写，合并唤醒。原生唤醒不可用时优先用 `schedule` 定时回查。
- **一手证据验收**。AGY 对照基线核查 diff，亲自运行构建、Lint、测试或关键路径检查，如实说明未验证项和原因。未经明确确认，不提交、推送、合并或部署。

### 审查摘要示例

下面用 L2 分页修复示意 AGY 如何裁决和复验，表格仅供参考，汇报时无需套用。

| 阶段 | 发现 | AGY 裁决与验证 |
| --- | --- | --- |
| 独立审查 | `CHANGES_REQUESTED`，空页仍请求下一页（P1），建议改变量名（P2） | 确认空页可复现，交原 Worker 修复。改名与故障无关，不采纳 |
| 增量复验 | Worker 修正了停止翻页的条件 | 核对增量 diff，重跑空页和末页用例，均通过 |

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
- **L3** “按 agy-codex-workflow 把串行任务队列改为并发执行，保留取消语义。先用大白话和我对大方向，点头后再让 Codex 查状态机和隐式调用方。”

## 插件目录

```text
agy-codex-workflow/
├── plugin.json                         插件清单与提示词
├── assets/logo.svg                     插件图标
├── rules/AGENTS.md                     全局工程规则
├── skills/agy-codex-workflow/SKILL.md  按需加载的编排流程与审查协议
├── README.md
├── LICENSE
└── .gitignore
```

## 许可证

[MIT License](LICENSE) · Copyright (c) 2026 MeLoDytonghua
