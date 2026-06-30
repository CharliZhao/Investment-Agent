# SOP：公司研究工作流（Company Research Workflow）

> **版本**：v1.0  
> **类型**：主工作流（Orchestrator）  
> **职责**：编排各子模块执行顺序，不重复实现分析细节

---

## 1. 适用场景

当用户要求对某家公司进行系统化研究时，本 SOP 作为**总调度器**，按序调用各专项 SOP 与 Knowledge 模块，最终生成结构化研究报告。

---

## 2. 工作流概览

```
用户输入：[公司名称/股票代码]
    ↓
[Gate 0] 数据完备性检查
    ↓
[Step 1] 业务理解 → 调用 knowledge/
    ↓
[Gate 1] 是否理解商业模式？
    ↓
[Step 2] 行业背景 → 调用 sop-industry-research.md
    ↓
[Step 3] 财务分析 → 调用 sop-financial-analysis.md
    ↓
[Step 4] 估值分析 → 调用 sop-valuation.md（可选）
    ↓
[Step 5] 风险识别 → 调用 knowledge/framework-*.md
    ↓
[Step 6] 综合结论
    ↓
[Gate 2] 质量自检
    ↓
[Output] 套用 templates/template-company-report.md
    ↓
完成
```

---

## 3. 执行步骤

### Step 0：数据完备性检查（Gate）

**输入验证**：确认以下数据是否具备

| 数据项 | 优先级 | 缺失时的处理 |
|--------|--------|--------------|
| 公司全称/股票代码 | 必须 | 中止流程，提示用户补充 |
| 最近3年财务数据 | 必须 | 中止流程，或标注"数据不足，结论置信度降低" |
| 所属行业/竞争对手 | 必须 | 尝试推断，标注"待用户确认" |
| 股权结构/管理层 | 推荐 | 继续执行，在报告中标注"数据缺失" |
| 近期重大事件 | 推荐 | 继续执行 |

**决策点**：
- ✅ 核心数据齐备 → 进入 Step 1
- ⚠️ 部分数据缺失 → 标注置信度，继续执行
- ❌ 核心数据缺失 → 提示用户补充，暂停流程

---

### Step 1：业务理解

**目标**：用 3 句话说清公司的商业模式

**执行动作**：
1. 描述主营业务（产品/服务）
2. 描述商业模式（如何变现）
3. 描述市场定位（产业链位置）

**调用知识**：
- 如涉及复杂商业模式，参考 `knowledge/framework-business-model.md`（如未来新增）
- 如涉及产业链分析，参考 `knowledge/framework-value-chain.md`（如未来新增）

**输出**：结构化业务描述（200-300字）

**Gate 1 - 质量检查**：
- [ ] 能否用一句话解释公司如何赚钱？
- [ ] 是否明确了核心客户群体？
- [ ] 是否明确了产业链位置？

**决策**：
- ✅ 通过 → 进入 Step 2
- ❌ 不通过 → 返回 Step 1，补充信息

---

### Step 2：行业背景分析

**调用**：`sop/sop-industry-research.md`

**调用参数**：
- `depth: summary` — 仅需行业背景，不需完整行业报告
- `focus: company-context` — 聚焦目标公司在行业中的位置

**执行范围**（由 Industry SOP 根据参数决定）：
- 行业生命周期判断
- 竞争格局梳理（CR3/CR5、波特五力）
- 目标公司在行业中的位置

**输出**：行业背景章节（由 Industry SOP 控制字数）

**失败路径**：
- 如行业信息不足 → 标注"行业数据缺失，仅基于公司自身分析"

---

### Step 3：财务分析

**调用**：`sop/sop-financial-analysis.md`

**调用参数**：
- `depth: full` — 完整财务分析（相比 Quick Scan 的精简版）
- `focus: quality-and-growth` — 重点关注盈利质量与成长性

**执行范围**（由 Financial SOP 根据参数决定）：
- 盈利能力分析
- 成长性分析
- 偿债能力分析
- 现金流质量分析

**知识依赖**：`knowledge/framework-financial-ratios.md`

**输出**：财务分析章节 + 关键财务指标表格

**失败路径**：
- 如财报数据少于3年 → 标注"历史数据不足，趋势判断置信度降低"
- 如现金流数据缺失 → 跳过现金流质量分析，在报告中标注

---

### Step 4：估值分析（可选）

**触发条件**：
- 用户明确要求估值
- 或 前序分析显示公司值得深入研究

**调用**：`sop/sop-valuation.md`

**知识依赖**：
- `knowledge/framework-dcf-valuation.md`
- `knowledge/framework-financial-ratios.md`

**输出**：估值区间 + 估值方法说明

**跳过条件**：
- 用户仅需初步研究（Quick Scan）
- 公司处于早期亏损期，估值模型不适用

---

### Step 5：风险识别

**目标**：列出主要反向风险，覆盖不同风险类别

**调用知识**：
- `knowledge/framework-porter-five-forces.md`（竞争风险）
- `knowledge/framework-moat-analysis.md`（护城河侵蚀风险）
- `knowledge/framework-macro-analysis.md`（宏观风险）

**风险分类维度**：
- 行业风险（政策、周期、技术替代）
- 公司风险（管理层、客户集中、执行力）
- 财务风险（杠杆、现金流、或有负债）
- 估值风险（估值过高、预期过度乐观）
- 外部风险（宏观、地缘、汇率）

**执行原则**：参考 `system/agent-principles.md` 第 2.4 节（风险显性化原则）

**输出**：风险清单（每类风险需说明触发条件与潜在影响）

---

### Step 6：综合结论

**执行动作**：
1. 总结投资亮点（2-3条，基于前序分析的正面发现）
2. 总结主要担忧（2-3条，基于 Step 5 的风险识别）
3. 明确观察重点（后续跟踪的关键指标/事件）
4. 给出研究结论（三选一）：
   - 值得深入研究（触发后续 Deep Research）
   - 暂时观望（进入 Watch List）
   - 不在关注范围（理由说明）

**输出**：执行摘要（300-500字）

---

### Gate 2：质量自检

在输出报告前，执行以下检查（参考 `system/agent-principles.md` 第 5 节）：

- [ ] 结论是否有数据支撑？
- [ ] 是否区分了事实与判断？
- [ ] 是否列出了主要反向风险？
- [ ] 是否使用了绝对化措辞（如"必涨""稳赚"）？
- [ ] 格式是否结构化、可检索？

**决策**：
- ✅ 全部通过 → 进入输出阶段
- ❌ 未通过 → 标注待完善项，进入输出阶段（附带质量提示）

---

### Output：套用模板

**调用**：`templates/template-company-report.md`

**填充章节**：
- 第一节：投资摘要（来自 Step 6）
- 第二节：公司概况（来自 Step 1）
- 第三节：行业与竞争格局（来自 Step 2）
- 第四节：财务分析（来自 Step 3）
- 第五节：估值分析（来自 Step 4，如适用）
- 第六节：风险因素（来自 Step 5）
- 第七节：附录（数据来源清单）

**输出**：结构化 Markdown 研究报告

---

## 4. 失败路径处理总结

| 失败场景 | 处理策略 |
|----------|----------|
| 核心数据完全缺失（公司名/代码） | 中止流程，提示用户补充 |
| 财务数据不足3年 | 继续执行，标注"数据不足，置信度降低" |
| 行业信息无法获取 | 跳过行业分析，仅基于公司自身分析 |
| 估值模型不适用（早期亏损） | 跳过估值章节，说明原因 |
| 用户中途补充新信息 | 从中断点恢复执行，更新前序结论 |

---

## 5. 与其他模块的调用关系

```
本 SOP（Company Research）
    ├── 调用 → sop/sop-industry-research.md（简化执行）
    ├── 调用 → sop/sop-financial-analysis.md（完整执行）
    ├── 调用 → sop/sop-valuation.md（按需执行）
    ├── 引用 → knowledge/framework-porter-five-forces.md
    ├── 引用 → knowledge/framework-moat-analysis.md
    ├── 引用 → knowledge/framework-macro-analysis.md
    └── 输出 → templates/template-company-report.md
```

---

## 6. 版本历史

| 版本 | 修改内容 | 日期 |
|------|----------|------|
| v1.0 | 初始版本，定位为 Orchestrator | 2026-06-30 |

---

*本 SOP 作为总调度器，不重复实现分析细节。所有分析方法论详见对应的 `knowledge/` 与专项 `sop/` 文件。*
