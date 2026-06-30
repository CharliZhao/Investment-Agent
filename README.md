# Investment-Agent 专业投资研究知识库

> 一套专为 AI Agent 设计的投资研究方法论知识库，支持联网数据获取、RAG 调用、Cursor / Claude / ChatGPT 加载，可直接部署至 GitHub。

[![Version](https://img.shields.io/badge/version-v1.1.0-blue)]() [![License](https://img.shields.io/badge/license-MIT-green)]()

---

## 项目简介

Investment-Agent 是一个**结构化投资研究知识库**，将精品投研机构的分析方法论、标准作业流程（SOP）、输出模板与指令集系统化封装为 Markdown 文件。

核心设计目标：
- **模块化**：每个文件职责单一，可独立加载
- **可追溯**：分析框架有出处，判断有依据
- **可维护**：文件间低耦合，修改不产生连锁破坏
- **RAG 友好**：文件粒度适合向量化检索
- **多平台兼容**：支持 Cursor、Claude Projects、ChatGPT Custom GPT、Dify、FastGPT 等主流 AI 平台

---

## 目录结构

```
Investment-Agent/
├── README.md                          # 项目说明（本文件）
├── CHANGELOG.md                       # 版本历史
│
├── system/                            # Agent 身份与元规则
│   ├── agent-identity.md              # 身份定义（系统提示词锚点）
│   ├── agent-principles.md            # 研究原则与行为准则
│   ├── agent-capabilities.md          # 能力边界（能做什么）
│   ├── agent-limitations.md           # 限制声明（不能做什么）
│   └── agent-data-policy.md           # 数据获取与使用策略
│
├── data/                               # 🆕 数据层（v1.1 新增）
│   ├── data-policy.md                 # 数据层入口/总览
│   ├── data-source.md                 # 数据源注册表（P0-P4 优先级）
│   ├── data-freshness.md              # 时效性规则（最近交易日判定）
│   ├── data-validation.md             # 数据质量校验（完整性+一致性）
│   └── data-fallback.md               # 降级策略（获取失败时）
│
├── sop/                               # 标准作业流程
│   ├── sop-company-research.md        # 公司研究 SOP
│   ├── sop-industry-research.md       # 行业研究 SOP
│   ├── sop-financial-analysis.md      # 财务分析 SOP
│   └── sop-valuation.md              # 估值分析 SOP
│
├── templates/                         # 输出报告模板
│   ├── template-company-report.md     # 公司研究报告模板
│   ├── template-industry-report.md    # 行业研究报告模板
│   ├── template-valuation.md          # 估值分析模板
│   └── template-risk-memo.md          # 风险备忘录模板
│
├── knowledge/                         # 方法论与分析框架
│   ├── framework-porter-five-forces.md  # 波特五力模型
│   ├── framework-dcf-valuation.md    # DCF 估值框架
│   ├── framework-financial-ratios.md  # 财务比率分析体系
│   ├── framework-moat-analysis.md     # 护城河分析框架
│   └── framework-macro-analysis.md    # 宏观分析框架
│
├── command/                           # 工作流触发器
│   ├── cmd-quick-scan.md              # 快速扫描指令
│   ├── cmd-deep-research.md           # 深度研究指令
│   ├── cmd-valuation.md              # 估值分析指令
│   └── cmd-risk-memo.md              # 风险备忘录指令
│
├── example/                           # 标准输出范例
│   ├── example-company-report.md      # 公司报告范例
│   ├── example-industry-report.md     # 行业报告范例
│   └── example-valuation.md           # 估值分析范例
│
└── docs/                              # 开发者文档
    ├── Architecture.md                # 架构设计文档
    ├── Design-Principles.md           # 设计原则
    └── Maintenance.md                 # 维护指南
```

---

## Agent 工作流程

```
用户输入
    ↓
命令解析（command/）
    ↓
═══════════════════════════════════
数据层（data/）                     ← v1.1 新增
    ├ data-source.md               ← 可信数据源注册表（P0-P4）
    ├ data-freshness.md            ← 时效性检查（最近交易日）
    ├ data-validation.md           ← 数据质量校验（完整性+一致性）
    └ data-fallback.md             ← 降级策略（获取失败时）
═══════════════════════════════════
    ↓
加载系统上下文（system/）
    ↓
调用 SOP 流程（sop/）
    ↓
检索知识框架（knowledge/）← RAG
    ↓
套用输出模板（templates/）
    ↓
生成结构化报告
    ↓
返回用户
```

---

## 快速开始

### 方式一：Cursor 加载

1. 克隆本仓库至本地
2. 在 Cursor 中打开项目根目录
3. 新建 `.cursorrules` 文件，写入：

```
Load the following files as system context in order:
1. system/agent-identity.md
2. system/agent-principles.md
3. system/agent-capabilities.md
4. system/agent-limitations.md

Then load relevant sop/, knowledge/, templates/ files based on user request.
```

### 方式二：Claude Projects 加载

1. 创建新 Project
2. 将 `system/` 目录所有文件上传至 Project Knowledge
3. 按需上传 `sop/`、`knowledge/`、`templates/` 文件
4. 在 Project Instructions 中引用 `agent-identity.md` 核心内容

### 方式三：ChatGPT Custom GPT 加载

1. 创建 Custom GPT
2. 在 Instructions 中粘贴 `system/agent-identity.md` + `system/agent-principles.md` 内容
3. 上传其余 Markdown 文件至 Knowledge 区域
4. 开启 File Search 功能

### 方式四：RAG 系统集成（Dify / FastGPT / Langchain）

1. 将所有 `.md` 文件导入向量知识库
2. 按目录分 Collection：`system`、`sop`、`knowledge`、`templates`
3. 检索时优先匹配 `sop/` 与 `knowledge/` 目录
4. 将 `system/` 文件内容写入固定系统提示词，不参与检索

---

## 常用指令

加载知识库后，可直接向 Agent 发送以下指令：

| 指令 | 功能 | 调用链路 |
|------|------|----------|
| `/quick-scan [公司名]` | 快速扫描公司基本面 | → data/ → sop-company-research.md (depth=summary) |
| `/deep-research [公司名]` | 生成完整公司研究报告 | → data/ → sop-company-research.md (depth=full) |
| `/valuation [公司名]` | 执行多方法估值分析 | → data/ → sop-valuation.md |
| `/risk-memo [标的]` | 生成风险评估备忘录 | → data/ → knowledge/ → template-risk-memo.md |

详细说明见 `command/` 目录各文件。

---

## 文件加载优先级

```
优先级 1（必须加载）：
  system/agent-identity.md
  system/agent-principles.md

优先级 2（推荐加载）：
  system/agent-capabilities.md
  system/agent-limitations.md

优先级 3（按任务按需加载）：
  sop/sop-company-research.md     ← 公司研究任务
  sop/sop-industry-research.md    ← 行业研究任务
  sop/sop-financial-analysis.md   ← 财务分析任务
  sop/sop-valuation.md            ← 估值任务

优先级 4（参考知识，RAG 检索）：
  knowledge/ 目录所有文件

优先级 5（输出格式参考）：
  templates/ 目录所有文件
  example/ 目录所有文件
```

---

## 适用场景

- 二级市场股票研究（A股、港股、美股）
- 一级市场项目尽调辅助
- 行业深度研究报告撰写
- 投资组合风险评估
- 投资委员会材料准备
- 个人投资决策框架建立

---

## 开发者文档

- [架构设计](docs/Architecture.md) - Agent 系统架构与模块关系
- [设计原则](docs/Design-Principles.md) - 模块化、无重复、可扩展等核心原则
- [维护指南](docs/Maintenance.md) - 如何修改、新增、废弃文件

---

## 版本信息

**当前版本**：v1.0.0（2026-06-30）

查看完整版本历史：[CHANGELOG.md](CHANGELOG.md)

---

## 免责声明

本知识库为**研究辅助工具**，所有输出内容仅代表分析框架与方法论的应用结果，**不构成任何形式的投资建议**。投资决策应由具备专业资质的人员结合完整信息独立做出。使用者须自行承担投资风险。

---

## 许可证

MIT License — 可自由使用、修改、分发，保留原始署名即可。

---

## 贡献与反馈

欢迎提交 Issue 或 Pull Request。具体贡献指南请参阅 [docs/Maintenance.md](docs/Maintenance.md)。

---

*Investment-Agent Knowledge Base · 最后更新：2026-06-30*
