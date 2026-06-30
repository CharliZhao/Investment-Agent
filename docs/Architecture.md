# 架构设计文档（Architecture）

## 1. 系统概览

Investment-Agent 是一个**声明式知识库驱动的 AI Agent 系统**，通过结构化 Markdown 文件定义 Agent 身份、工作流程、分析框架与输出标准。

### 核心设计理念

- **声明式优于指令式**：用文件定义"做什么"而非代码编写"怎么做"
- **知识外置化**：方法论存储在 Markdown 中，而非硬编码在 Prompt 里
- **模块正交性**：每个文件职责单一，修改一个模块不影响其他模块

---

## 2. 分层架构

```
┌─────────────────────────────────────────────────┐
│              User Interface Layer               │
│   (Cursor / Claude / ChatGPT / Dify / API)     │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│           Command Dispatcher Layer              │
│      (command/*.md - Workflow Triggers)         │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│              Data Layer (v1.1) 🆕               │
│  (data/*.md - Data Acquisition + Validation)    │
│  ├ data-source.md                              │
│  ├ data-freshness.md                           │
│  ├ data-validation.md                          │
│  └ data-fallback.md                            │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│            System Context Layer                 │
│  (system/*.md - Identity / Principles / Rules)  │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│          Standard Operating Procedure           │
│        (sop/*.md - Research Workflows)          │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│           Knowledge Retrieval Layer             │
│    (knowledge/*.md - Frameworks & Methods)      │
│              (RAG / Vector Search)              │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│            Template Application Layer           │
│   (templates/*.md - Structured Output Format)   │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│              Output Validation Layer            │
│    (example/*.md - Quality Calibration)         │
└─────────────────────────────────────────────────┘
```

---

## 3. 模块职责矩阵

| 目录 | 职责 | 加载方式 | 可变性 |
|------|------|----------|--------|
| `system/` | 定义 Agent 身份、原则、边界 | 固定加载至系统提示词 | 低（基本不变） |
| `command/` | 解析用户意图，路由到对应 SOP | 按用户输入触发 | 中（可扩展新指令） |
| `sop/` | 定义分步执行流程 | 按任务类型加载 | 中（可优化步骤） |
| `knowledge/` | 提供分析方法论与框架 | RAG 检索 / 按需引用 | 高（可持续扩展） |
| `templates/` | 规定输出格式 | SOP 末端调用 | 中（格式标准化） |
| `example/` | 校准输出质量 | 可选参考 | 高（持续积累案例） |

---

## 4. 数据流与调用关系

### 典型调用链（以 `/deep-research` 为例）

```
用户输入: "/deep-research 宁德时代"
    ↓
[1] Command Dispatcher
    加载: command/cmd-deep-research.md
    识别: 公司深度研究任务
    ↓
[2] System Context 注入
    加载: system/agent-identity.md
          system/agent-principles.md
    确立: Agent 角色与行为准则
    ↓
[3] SOP 执行
    加载: sop/sop-company-research.md
    步骤:
      3.1 信息收集清单确认
      3.2 调用 sop/sop-industry-research.md (行业背景)
      3.3 调用 sop/sop-financial-analysis.md (财务分析)
      3.4 调用 sop/sop-valuation.md (估值建模)
    ↓
[4] Knowledge 检索（并行）
    RAG 召回:
      - knowledge/framework-porter-five-forces.md (竞争格局)
      - knowledge/framework-moat-analysis.md (护城河)
      - knowledge/framework-dcf-valuation.md (DCF 公式)
      - knowledge/framework-financial-ratios.md (财务比率)
    ↓
[5] Template 套用
    加载: templates/template-company-report.md
    填充: 各章节内容（业务、财务、估值、风险）
    ↓
[6] Quality Check
    参考: example/example-company-report.md
    校准: 格式一致性、数据完整性
    ↓
[7] 输出
    返回: 结构化 Markdown 研究报告
```

---

## 5. 文件依赖关系图

```
system/agent-identity.md (根节点)
    ├── system/agent-principles.md (行为准则)
    ├── system/agent-capabilities.md (能力声明)
    └── system/agent-limitations.md (边界声明)

command/cmd-*.md (触发器)
    └── 路由至对应 sop/

sop/sop-company-research.md (主流程)
    ├── 引用 → sop/sop-industry-research.md
    ├── 引用 → sop/sop-financial-analysis.md
    └── 引用 → sop/sop-valuation.md

sop/sop-valuation.md (估值流程)
    ├── 知识依赖 → knowledge/framework-dcf-valuation.md
    ├── 知识依赖 → knowledge/framework-financial-ratios.md
    └── 输出模板 → templates/template-valuation.md

knowledge/framework-*.md (方法论)
    └── 被 sop/ 按需引用（无固定依赖）

templates/template-*.md (输出格式)
    └── 被 sop/ 流程末端调用

example/example-*.md (范例)
    └── 质量校准参考（非强依赖）
```

---

## 6. 可扩展性设计

### 6.1 水平扩展（新增同类模块）

- 新增行业：`knowledge/framework-industry-[行业名].md`
- 新增估值方法：`knowledge/framework-valuation-[方法名].md`
- 新增报告类型：`templates/template-[类型].md`

### 6.2 垂直扩展（新增流程层）

```
现有: User → Command → SOP → Knowledge → Template
可扩展: User → Command → SOP → Knowledge → Template → Post-Processing
```

例如新增：
- `post-process/` 目录：报告审核、数据校验、风险二次扫描

### 6.3 平台适配层

不同平台加载方式：

| 平台 | system/ | sop/ | knowledge/ | templates/ |
|------|---------|------|-----------|-----------|
| Cursor | `.cursorrules` 固定加载 | 按需引用 | RAG 检索 | 按需引用 |
| Claude Projects | Project Instructions | Project Knowledge | Project Knowledge | Project Knowledge |
| ChatGPT GPT | Instructions 合并 | Knowledge 上传 | Knowledge 上传 + File Search | Knowledge 上传 |
| Dify RAG | System Prompt 固定 | 向量化 | 向量化 | 向量化 |

---

## 7. 性能优化考虑

### 7.1 Context 管理

- `system/` 固定加载（约 4KB）
- `sop/` 按需加载单个文件（约 2-3KB/文件）
- `knowledge/` RAG 召回 Top-3（约 6-9KB）
- `templates/` 末端加载（约 2KB）

总计单次任务 Context 消耗：约 15-20KB，远低于现代 LLM 的 128K-1M Context Window。

### 7.2 RAG 检索策略

- 对 `knowledge/` 目录启用向量检索
- 对 `system/` 和 `sop/` 不参与检索（固定路由）
- 检索 Query 构造：`[用户问题] + [当前 SOP 步骤标题]`

---

## 8. 容错与降级

### 8.1 文件缺失处理

```python
if not exists("sop/sop-company-research.md"):
    fallback_to("通用研究流程")
    log("Missing SOP file, using default workflow")
```

### 8.2 知识召回失败

```python
if rag_result.empty():
    use("system/agent-capabilities.md 中声明的通用方法")
    warn_user("部分方法论未能加载，输出可能简化")
```

---

## 9. 版本演进路径

### v1.0（当前）
- 核心 system/ + sop/ + knowledge/ + templates/
- 支持公司/行业/估值/风险四类研究

### v1.1（规划）
- 新增宏观研究 SOP
- 新增债券分析框架
- 增加多语言模板（英文报告）

### v2.0（规划）
- 引入多 Agent 协作（研究员 Agent + 风控 Agent）
- 支持实时数据接入（API 插件）
- 工作流可视化编排

---

## 10. 与其他文档的关系

- 设计原则详见：`docs/Design-Principles.md`
- 维护流程详见：`docs/Maintenance.md`
- 版本历史详见：`CHANGELOG.md`
