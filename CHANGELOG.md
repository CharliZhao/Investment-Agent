# CHANGELOG

本文件记录 Investment-Agent 知识库的所有重要变更。

版本格式遵循 [语义化版本 2.0.0](https://semver.org/lang/zh-CN/)，变更日期格式为 `YYYY-MM-DD`。

---

## [v1.1.0] - 2026-06-30 🚀

### 🆕 新增 Data Layer（数据层）

Investment-Agent 从 v1.0（纯 RAG 离线分析）升级到 v1.1（具备数据层架构），为 v2.0 联网 Agent 做准备。

### ✨ 新增模块

#### Data Layer（data/）
- `data-policy.md` - 数据层入口与模块总览
- `data-source.md` - 可信数据源注册表（P0-P4 优先级体系）
  - P0：交易所/公司官网（官方一手）
  - P1：财经数据 API（Yahoo Finance / Alpha Vantage / Finnhub）
  - P2：付费终端（Wind / Choice / Bloomberg，需授权）
  - P3：行业研报/券商报告
  - P4：投资者社区（仅供参考）
- `data-freshness.md` - 时效性规则
  - 采用"最近交易日"判定，而非固定天数
  - 兼容全球市场（A股/港股/美股不同交易日历）
  - 财务数据时效性：<3月 ✅ | 3-6月 ✅ | 6-12月 ⚠️ | >12月 ❌
- `data-validation.md` - 数据质量校验
  - 完整性检查（必须/重要/次要三级）
  - 一致性检查（多源交叉验证 + 冲突处理决策树）
  - 异常值检测（PE>200、ROE>50% 等自动触发）
- `data-fallback.md` - 降级策略
  - 重试策略（3次重试，间隔递增）
  - 数据源降级链（P0→P1→P2→P3→P4）
  - 缓存策略（股价不缓存、财报24h、行业7天）

### 📊 架构升级

```
v1.0：Command → System → SOP → Knowledge → Template
v1.1：Command → Data Layer → System → SOP → Knowledge → Template
```

- 总文件数：36 个（新增 5 个 data/ 文件）

---

## [v1.0.0] - 2026-06-30 🎉

### 🎉 正式发布

Investment-Agent 专业投资研究知识库 v1.0.0 正式发布！经过完整的架构设计与多轮打磨，现已达到生产级（Production-Ready）标准。

### ✨ 核心特性

#### 清晰的分层架构
- **Command 层**：纯触发器，负责解析输入与路由
- **SOP 层**：工作流编排器（Orchestrator），包含决策逻辑与质量检查
- **Knowledge 层**：方法论框架，可独立扩展
- **Template 层**：标准化输出格式

#### 智能决策工作流
- **Decision Gate**：每个步骤都有判断节点
- **Exception Detection**：自动识别财务异常
- **Parameter-Driven**：参数化调用，支持不同深度（summary/full）
- **Cross-Validation**：多方法交叉验证，方法差异自动检测

#### 专业级质量保障
- **多级 Gate 检查**：Gate 0（输入验证）→ Gate 1（中间检查）→ Gate 2（质量自检）
- **强制敏感性分析**：估值必须进行敏感性分析
- **假设显性化**：所有关键假设必须明确列出
- **风险前置**：每份报告必须包含风险提示

### 📦 核心模块（已冻结 v1.0 Stable）

#### 系统核心 (system/)
- `agent-identity.md` - Agent 身份定义 **[v1.0 Stable - 核心冻结]**
- `agent-principles.md` - 研究原则（证据优先、风险显性化、双向验证）**[v1.0 Stable - 核心冻结]**
- `agent-capabilities.md` - 能力边界声明
- `agent-limitations.md` - 明确限制与免责声明
- `agent-data-policy.md` - 数据获取与使用策略 **[v1.0 新增 - 系统级规则]**

#### 标准作业流程 (sop/)
- `sop-company-research.md` - 公司研究总调度器（Orchestrator）**[v1.0 Stable - 核心冻结]**
- `sop-industry-research.md` - 行业研究工作流（参数化调用）**[v1.0 Stable - 核心冻结]**
- `sop-financial-analysis.md` - 财务分析引擎 + 异常检测 + 行业差异化 **[v1.0 Stable - 核心冻结]**
- `sop-valuation.md` - 估值工作流 + 方法适用性判断 + 交叉验证 **[v1.0 Stable - 核心冻结]**

#### 方法论框架 (knowledge/)
- `framework-porter-five-forces.md` - 波特五力模型详解
- `framework-dcf-valuation.md` - DCF 估值公式、WACC 计算、敏感性分析
- `framework-financial-ratios.md` - 财务比率体系（盈利、成长、偿债、效率、现金流）
- `framework-moat-analysis.md` - 护城河分析框架（五大来源、评级体系、侵蚀信号）
- `framework-macro-analysis.md` - 宏观分析框架（周期判断、政策环境、传导矩阵）

#### 输出模板 (templates/)
- `template-company-report.md` - 公司研究报告标准结构
- `template-industry-report.md` - 行业研究报告标准结构
- `template-valuation.md` - 估值分析报告模板（含敏感性矩阵）
- `template-risk-memo.md` - 风险备忘录模板

#### 工作流触发器 (command/) **[v1.0 全部重构]**
- `cmd-quick-scan.md` - 快速扫描触发器（depth=summary）
- `cmd-deep-research.md` - 深度研究触发器（depth=full）
- `cmd-valuation.md` - 估值分析触发器
- `cmd-risk-memo.md` - 风险备忘录触发器

**重构要点**：所有 Command 统一为纯触发器模式（Input → Router → Call SOP → Call Template → Return），不包含任何分析逻辑实现。

#### 标准范例 (example/)
- `example-company-report.md` - 宁德时代公司研究报告范例
- `example-industry-report.md` - 半导体设备行业研究范例
- `example-valuation.md` - 消费品公司估值分析范例

#### 开发者文档 (docs/)
- `Architecture.md` - 系统架构设计（分层架构、数据流、调用关系、扩展路径）
- `Design-Principles.md` - 设计原则（模块化、DRY、可扩展、可追溯、版本友好）
- `Maintenance.md` - 维护指南（修改流程、版本管理、发布流程、贡献指南）

### 🎯 架构亮点

#### 1. Orchestrator 模式
每个主 SOP 都是编排器而非执行器：
- 不重复实现分析细节
- 通过参数化调用子模块
- 决策逻辑集中管理

#### 2. Decision-Driven Workflow
每个步骤都包含：
```
目标 → 执行 → 判断 → 输出
```
不是简单的指标清单，而是智能决策流程。

#### 3. 数据获取三级优先级 **[v1.0 新增]**
```
P1: 用户上传资料（最高优先级）
    └ 优先采信，明确标注来源
    
P2: 公开可信数据（自动获取）
    └ Agent 主动尝试获取，无需默认要求用户提供
    
P3: 知识库（RAG）
    └ 仅提供方法论框架，不作为实时数据来源
    
P4: 用户补充（最后手段）
    └ 关键数据缺失或冲突时再询问
```

**核心理念**：
- Agent 应主动尝试获取公开数据，而非默认要求用户提供
- 用户提供的数据优先级最高，Agent 应优先采信
- 数据缺失时，先判断是否影响分析，再决定是否中止流程

#### 4. 行业差异化设计
```
如果行业为金融 → 重点分析 NIM、拨备、资本充足率
如果行业为互联网 → 重点分析 ARPU、CAC、LTV
如果行业为零售 → 重点分析库存周转、坪效
```
可扩展至更多行业专项框架。

#### 5. 异常检测机制
自动触发条件：
- 超高 ROE（>30%）
- 盈利与现金流背离
- 毛利率异常变化（>±10ppt）
- 负债率突增（>20ppt）
- 营收利润增速背离（>15ppt）

### 📊 统计数据

- **总文件数**：30 个 Markdown 文件（29 个知识库文件 + 1 个 .gitignore）
- **核心冻结文件**：6 个（Identity, Principles, 4个核心SOP）
- **系统级规则**：5 个（Identity, Principles, Capabilities, Limitations, Data Policy）
- **代码行数**：约 12,000 行（含注释与空行）
- **覆盖场景**：公司研究、行业研究、财务分析、估值建模、风险评估
- **支持资产类别**：A股、港股、美股、ETF、可转债
- **方法论框架**：5 个核心框架（波特五力、DCF、财务比率、护城河、宏观）

### 🎓 设计哲学

1. **声明式优于指令式**：用文件定义"做什么"而非代码编写"怎么做"
2. **知识外置化**：方法论存储在 Markdown 中，而非硬编码在 Prompt 里
3. **模块正交性**：每个文件职责单一，修改一个模块不影响其他模块
4. **原则导向而非机械规则**：强调判断力而非僵化套用固定比例
5. **稳定核心 + 灵活外围**：核心身份与原则冻结，外围可持续迭代

### 🚀 平台支持

- ✅ Cursor（通过 `.cursorrules` 加载）
- ✅ Claude Projects（上传至 Project Knowledge）
- ✅ ChatGPT Custom GPT（粘贴至 Instructions + Knowledge 上传）
- ✅ Dify / FastGPT（向量化知识库）
- ✅ LangChain / RAG 系统（Markdown 原生支持）

### 📝 使用示例

```bash
# 快速扫描
/quick-scan 腾讯

# 深度研究
/deep-research 宁德时代

# 估值分析
/valuation TSLA

# 风险评估
/risk-memo 比亚迪
```

### 🔧 技术细节

- **文件格式**：纯 Markdown，无外部依赖
- **版本控制**：Git 友好，每个文件可独立 Diff
- **RAG 优化**：文件粒度适合向量检索（500-2500 字/文件）
- **Context 管理**：单次任务 Context 消耗约 15-20KB

---

## [Unreleased]

### 🚧 计划中的功能

以下功能正在开发或计划中，将在后续版本发布：

#### v1.1.0（计划 2026-Q3）
- [ ] 新增宏观研究专项 SOP
- [ ] 新增债券分析框架
- [ ] 新增 ESG 评估框架
- [ ] 行业专项框架：金融、互联网、零售、制造业
- [ ] 英文报告模板支持

#### v1.2.0（计划 2026-Q4）
- [ ] 新增量化策略分析 SOP
- [ ] 新增投资组合管理模板
- [ ] 多语言支持（中英切换）
- [ ] 增强版敏感性分析可视化

#### v2.0.0（计划 2027-Q1）
- [ ] 多 Agent 协作架构
- [ ] 实时数据接入插件
- [ ] 工作流可视化编排工具
- [ ] 单元测试框架

---

## 版本号说明

版本号格式：`v主版本号.次版本号.修订号`

- **主版本号**：不兼容的 API 变更（如修改 system/ 核心逻辑）
- **次版本号**：向下兼容的功能新增（如新增 SOP / 新增 Knowledge）
- **修订号**：向下兼容的问题修复（如修正公式错误、文档错别字）

---

## 变更类型说明

- `Added` - 新增功能
- `Changed` - 功能变更
- `Deprecated` - 标记为即将废弃
- `Removed` - 移除功能（通常在主版本升级时）
- `Fixed` - 问题修复
- `Security` - 安全相关修复

---

*最后更新：2026-06-30 | 当前版本：v1.0.0*

