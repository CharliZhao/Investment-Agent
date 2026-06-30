# 设计原则（Design Principles）

## 1. 核心原则概览

Investment-Agent 知识库的设计遵循以下五大核心原则：

| 原则 | 目标 | 反模式 |
|------|------|--------|
| **模块化** | 单一职责，低耦合 | 一个文件包含多个不相关概念 |
| **无重复** | 单一真相来源（Single Source of Truth） | 同一概念在多处定义 |
| **可扩展** | 新增功能不破坏现有结构 | 修改核心文件才能扩展 |
| **可追溯** | 引用清晰，来源明确 | 隐式依赖，难以定位 |
| **版本友好** | 纯文本，易 Diff，易回滚 | 二进制格式，不可 Git 管理 |

---

## 2. 模块化原则（Modularity）

### 2.1 单一职责

**定义**：每个文件只描述一个概念或流程。

**正例**：
```
framework-dcf-valuation.md    ← 只讲 DCF 估值方法
framework-financial-ratios.md ← 只讲财务比率体系
```

**反例**：
```
❌ framework-valuation-and-finance.md  ← 混合了估值与财务分析
```

### 2.2 职责边界

| 文件类型 | 应包含 | 不应包含 |
|----------|--------|----------|
| `system/` | Agent 元规则 | 具体分析方法 |
| `sop/` | 执行步骤 | 方法论细节 |
| `knowledge/` | 方法论与框架 | 执行流程 |
| `templates/` | 输出格式 | 分析逻辑 |
| `command/` | 指令路由 | SOP 实现细节 |

### 2.3 文件大小建议

- `system/` 文件：500-1500 字
- `sop/` 文件：800-2000 字
- `knowledge/` 文件：1000-2500 字
- `templates/` 文件：500-1500 字
- 超出范围时应拆分为多个文件

---

## 3. 无重复原则（DRY - Don't Repeat Yourself）

### 3.1 单一真相来源

**核心规则**：同一个概念只在一个文件中详细定义，其他地方通过文件名引用。

**示例**：

波特五力模型的定义**只**出现在：
```
knowledge/framework-porter-five-forces.md
```

其他文件引用方式：
```markdown
## 竞争格局分析

参考 `knowledge/framework-porter-five-forces.md` 执行五力分析。
```

**禁止**：在多个文件中重复书写五力模型的完整内容。

### 3.2 引用规范

| 引用场景 | 推荐方式 |
|----------|----------|
| SOP 引用 Knowledge | `参考 knowledge/framework-xxx.md` |
| SOP 引用 Template | `调用 templates/template-xxx.md` |
| SOP 引用另一个 SOP | `执行 sop/sop-xxx.md 流程` |
| Knowledge 间引用 | `与 framework-yyy.md 配合使用` |

### 3.3 允许的轻量重复

以下情况允许最小化重复（不超过一句话）：

- 文件头部的"用途说明"
- 交叉引用时的一句话概括
- 关键术语的简短定义（附带完整定义的文件引用）

---

## 4. 可扩展原则（Extensibility）

### 4.1 开闭原则（Open-Closed Principle）

**对扩展开放，对修改封闭**

新增功能时：
- ✅ 新增文件（如 `knowledge/framework-new-concept.md`）
- ✅ 在相关 SOP 中新增引用
- ❌ 修改 `system/agent-identity.md` 等核心文件

### 4.2 命名规范（便于扩展）

| 目录 | 命名模式 | 示例 |
|------|----------|------|
| `system/` | `agent-[属性].md` | `agent-identity.md` |
| `sop/` | `sop-[研究类型].md` | `sop-company-research.md` |
| `knowledge/` | `framework-[主题].md` | `framework-dcf-valuation.md` |
| `templates/` | `template-[报告类型].md` | `template-company-report.md` |
| `command/` | `cmd-[动作].md` | `cmd-deep-research.md` |
| `example/` | `example-[类型].md` | `example-company-report.md` |

### 4.3 扩展检查清单

新增文件时，确保：

- [ ] 文件名符合所在目录的命名规范
- [ ] 文件头部包含：用途、关联文件、最后更新日期
- [ ] 更新 `README.md` 的目录结构
- [ ] 在相关 SOP 或 Command 中添加引用
- [ ] 如是新功能，更新 `CHANGELOG.md`

---

## 5. 可追溯原则（Traceability）

### 5.1 引用路径透明

任何结论都能追溯到具体文件与章节。

**示例**：

```markdown
## 估值分析

本节执行以下步骤：
1. 选择估值方法 → 参考 `sop/sop-valuation.md` 第3节
2. 构建 DCF 模型 → 参考 `knowledge/framework-dcf-valuation.md`
3. 套用输出模板 → 参考 `templates/template-valuation.md`
```

### 5.2 数据来源标注

在输出报告中：

```markdown
**营收增速**：23%（来源：公司 2025 年年报第 12 页）
**行业平均 PE**：18x（来源：Wind 行业数据，截至 2026-06-30）
```

### 5.3 版本追溯

- 每个文件应在头部或尾部注明最后修改日期
- 重大修改应在 `CHANGELOG.md` 中记录
- 配合 Git Commit Message 实现完整追溯

---

## 6. 版本控制友好原则

### 6.1 纯文本优先

- ✅ Markdown（`.md`）
- ✅ 纯文本配置（如 `.cursorrules`）
- ❌ Word（`.docx`）
- ❌ PDF（不可编辑）
- ❌ 图片嵌入的长文（难以 Diff）

### 6.2 Git 最佳实践

**Commit Message 规范**：

```
[类型] 简短描述

详细说明（可选）

类型：
- feat: 新增功能
- fix: 修复错误
- docs: 文档更新
- refactor: 重构（不改变功能）
- style: 格式调整（不改变逻辑）
```

**示例**：
```
feat: 新增宏观分析框架

- 新建 knowledge/framework-macro-analysis.md
- 在 sop-industry-research.md 中引用
- 更新 README.md 目录
```

### 6.3 分支策略

```
main          ← 稳定版本（v1.0, v1.1 等）
  ↑
develop       ← 开发分支（日常开发）
  ↑
feature/xxx   ← 功能分支（独立功能开发）
```

---

## 7. 反模式（Anti-Patterns）

### 7.1 反模式清单

| 反模式 | 问题 | 正确做法 |
|--------|------|----------|
| 巨型文件 | 一个文件超过 3000 字 | 拆分为多个文件 |
| 循环依赖 | A 引用 B，B 又引用 A | 提取公共部分到 C |
| 隐式依赖 | 代码中引用但文档未说明 | 在文件头部明确列出依赖 |
| 硬编码数据 | 财务数据写死在 SOP 中 | 数据应由用户提供或 RAG 检索 |
| 过度抽象 | 为一次使用创建复杂框架 | 优先简单直接，需要时再抽象 |

### 7.2 重构信号

出现以下情况时应考虑重构：

- 同一段内容在 3 个以上文件中出现
- 修改一个功能需要同时改 5 个以上文件
- 新人理解一个流程需要跳转超过 10 个文件
- 文件名与内容不匹配

---

## 8. 文件间耦合度管理

### 8.1 耦合度分级

| 耦合等级 | 描述 | 允许场景 |
|----------|------|----------|
| 0 级（无耦合） | 完全独立 | `knowledge/` 中的独立框架 |
| 1 级（引用耦合） | 仅通过文件名引用 | SOP 引用 Knowledge |
| 2 级（内容耦合） | 一个文件内容依赖另一个 | `templates/` 中某些字段依赖 `sop/` 定义 |
| 3 级（结构耦合） | 修改一个影响另一个结构 | ❌ 应避免 |

### 8.2 降低耦合的技巧

- 使用接口约定而非具体实现（如模板定义字段名，但不规定具体内容）
- 通过命名约定而非显式依赖（如 `sop-*.md` 默认会寻找对应的 `template-*.md`）
- 引入中间层（如 `command/` 层解耦用户输入与 SOP 实现）

---

## 9. 与其他文档的关系

- 架构实现详见：`docs/Architecture.md`
- 具体维护流程详见：`docs/Maintenance.md`
- 版本历史详见：`CHANGELOG.md`

---

## 10. 原则优先级

当原则冲突时，按以下优先级决策：

1. **无重复** > 模块化（宁可合并文件，也不重复内容）
2. **可追溯** > 可扩展（优先保证现有内容可追溯，再考虑未来扩展）
3. **模块化** > 版本友好（必要时可引入辅助工具，但不牺牲模块设计）

---

*本文档最后更新：2026-06-30*
