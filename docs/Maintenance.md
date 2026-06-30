# 维护指南（Maintenance Guide）

## 1. 维护原则

本项目遵循**最小破坏性变更**原则：
- 新增功能优先通过新增文件实现
- 修改现有文件时评估影响范围
- 废弃功能先标记 `[DEPRECATED]`，下个主版本再删除

---

## 2. 文件修改流程

### 2.1 修改 `system/` 目录文件

**影响范围**：全局（所有 SOP 与 Command 都依赖 system/）

**稳定性声明**：
- `agent-identity.md` 与 `agent-principles.md` 已标记为 **v1.0 Stable（核心冻结）**
- 除非角色定位或底层原则发生根本性变化，否则不再修改
- 后续优化重点应放在 `sop/`、`knowledge/`、`templates/` 等外围模块

**修改前检查清单**：
- [ ] 确认修改是否真的需要触碰核心文件（优先考虑在外围模块解决）
- [ ] 修改是否会影响现有 SOP 的执行逻辑？
- [ ] 修改是否会改变 Agent 的输出风格？
- [ ] 是否需要同步更新 `docs/Architecture.md`？

**修改流程**：
```
1. 在 feature 分支修改
2. 运行回归测试（使用 example/ 中的案例验证输出一致性）
3. 更新 CHANGELOG.md
4. 提交 PR，标注 [BREAKING CHANGE] 如适用
5. 合并后更新版本号（主版本号 +1 如有破坏性变更）
```

**示例 Commit Message**：
```
refactor(system): 优化 agent-principles.md 中的风险提示原则

- 将"风险前置"原则细化为三级分类
- 影响：所有涉及风险分析的 SOP 需遵循新分类标准
- 关联：docs/Architecture.md 第 3 节

[BREAKING CHANGE] 风险分析输出格式变更
```

---

### 2.2 修改 `sop/` 目录文件

**影响范围**：中等（影响相关研究类型的输出）

**修改场景**：
- 优化研究步骤顺序
- 新增质量检查环节
- 细化某个步骤的执行逻辑

**修改流程**：
```
1. 确认修改不违反 system/agent-principles.md
2. 检查是否需要同步更新对应的 templates/
3. 更新 example/ 中对应的范例（如输出格式变化）
4. 在 CHANGELOG.md 中记录
5. 版本号次版本号 +1（如 v1.0 → v1.1）
```

**示例**：
```
feat(sop): sop-valuation.md 新增敏感性分析步骤

- 在第 4 节后新增"敏感性矩阵"生成步骤
- 同步更新 templates/template-valuation.md
- 同步更新 example/example-valuation.md
- 向下兼容：旧流程仍可用，敏感性分析为可选项
```

---

### 2.3 修改 `knowledge/` 目录文件

**影响范围**：最小（仅影响引用该文件的 SOP）

**修改场景**：
- 方法论更新（如新增 DCF 变种）
- 修正公式错误
- 补充案例说明

**修改流程**：
```
1. 修改 knowledge/ 文件
2. 检查 sop/ 中引用该文件的位置
3. 确认引用方式（"参考 xxx.md"）是否仍适用
4. 更新 CHANGELOG.md
5. 版本号修订号 +1（如 v1.0.0 → v1.0.1）
```

**无需更新**：
- example/ 文件（除非方法论变更导致输出格式变化）
- templates/ 文件（knowledge 是内容而非格式）

---

### 2.4 修改 `templates/` 目录文件

**影响范围**：中等（影响所有使用该模板的输出）

**修改场景**：
- 调整章节顺序
- 新增必填字段
- 优化表格格式

**修改流程**：
```
1. 修改 templates/ 文件
2. 同步更新 example/ 中对应范例
3. 检查 sop/ 中调用该模板的步骤说明
4. 更新 CHANGELOG.md
5. 版本号次版本号 +1
```

**重要**：模板字段命名应保持向下兼容，新增字段标注为 `(可选)` 或 `(新增于 v1.1)`。

---

## 3. 新增文件流程

### 3.1 新增 `knowledge/` 文件

**场景**：新增一个分析框架或方法论

**流程**：
```
1. 创建文件：knowledge/framework-[主题名].md
2. 文件头部包含：
   - 用途说明
   - 适用场景
   - 与其他框架的关系
3. 在相关 sop/ 中引用该文件
4. 在 README.md 的目录结构中添加
5. 更新 CHANGELOG.md
6. 可选：在 example/ 中新增使用该框架的范例
```

**文件模板**：
```markdown
# [框架名称]（[英文名称]）

## 1. 框架概述
[一句话说明用途]

## 2. 适用场景
- 场景 1
- 场景 2

## 3. 核心内容
[方法论详细内容]

## 4. 与其他模块的关系
- 引用自：sop/xxx.md
- 配合使用：knowledge/yyy.md

## 5. 使用示例
[简短示例]

---
*最后更新：YYYY-MM-DD*
```

---

### 3.2 新增 `sop/` 文件

**场景**：新增一种研究类型（如债券分析、量化策略分析）

**流程**：
```
1. 创建文件：sop/sop-[研究类型].md
2. 明确该 SOP 的输入、执行步骤、输出
3. 引用相关 knowledge/ 文件
4. 创建对应 templates/template-[类型].md
5. 创建对应 command/cmd-[类型].md（如需用户直接调用）
6. 在 example/ 中新增范例
7. 更新 README.md
8. 更新 CHANGELOG.md（作为新功能）
9. 版本号次版本号 +1
```

---

### 3.3 新增 `command/` 文件

**场景**：新增一个用户可直接调用的指令

**流程**：
```
1. 创建文件：command/cmd-[动作名].md
2. 在文件中定义：
   - 指令标识（如 /xxx）
   - 触发条件
   - 调用链路（Command → SOP → Knowledge → Template）
   - 输出示例
3. 更新 README.md 的"常用指令"表格
4. 更新 CHANGELOG.md
5. 版本号次版本号 +1
```

---

### 3.4 新增 `templates/` 文件

**场景**：新增一种报告格式

**流程**：
```
1. 创建文件：templates/template-[类型].md
2. 定义清晰的章节结构与字段说明
3. 在对应 sop/ 文件的末端添加引用
4. 在 example/ 中创建填充范例
5. 更新 README.md
6. 更新 CHANGELOG.md
```

---

## 4. 文件废弃流程

### 4.1 标记为废弃

**不要直接删除文件**，先标记 `[DEPRECATED]`：

```markdown
# [DEPRECATED] 本文件已废弃

> 本文件自 v1.2.0 起废弃，请使用 `knowledge/framework-new-version.md` 替代。

---

[原始内容保留...]
```

同时在 `README.md` 和 `CHANGELOG.md` 中标注。

### 4.2 正式移除

在下一个主版本（如 v2.0.0）时：
```
1. 删除文件
2. 从 README.md 中移除
3. 在 CHANGELOG.md 中记录 [BREAKING CHANGE]
4. 检查所有 sop/ 中的引用，确保已替换
```

---

## 5. 版本管理规范

### 5.1 版本号规则（Semantic Versioning）

```
v主版本号.次版本号.修订号

示例：v1.2.3
  - 主版本号(1): 不兼容的 API 变更（如修改 system/ 核心逻辑）
  - 次版本号(2): 向下兼容的功能新增（如新增 SOP / 新增 Knowledge）
  - 修订号(3): 向下兼容的问题修复（如修正公式错误、文档错别字）
```

### 5.2 何时升级版本号

| 变更类型 | 版本号变化 | 示例 |
|----------|-----------|------|
| 修复错别字、公式小错误 | 修订号 +1 | v1.0.0 → v1.0.1 |
| 新增 knowledge/ 文件 | 修订号 +1 | v1.0.1 → v1.0.2 |
| 新增 sop/ 或 command/ | 次版本号 +1 | v1.0.2 → v1.1.0 |
| 优化 sop/ 流程不破坏兼容性 | 次版本号 +1 | v1.1.0 → v1.2.0 |
| 修改 system/ 核心原则 | 主版本号 +1 | v1.2.0 → v2.0.0 |
| 删除废弃文件 | 主版本号 +1 | v1.x.x → v2.0.0 |

### 5.3 Git Tag 与 CHANGELOG 配合

每次发布新版本时：
```bash
# 1. 更新 CHANGELOG.md
# 2. 提交变更
git add .
git commit -m "chore: bump version to v1.1.0"

# 3. 打标签
git tag -a v1.1.0 -m "Release v1.1.0: 新增债券分析 SOP"

# 4. 推送
git push origin main --tags
```

---

## 6. 质量检查清单

### 6.1 新增文件前检查

- [ ] 文件名符合命名规范
- [ ] 文件头部包含用途说明
- [ ] 引用关系清晰（明确列出依赖的其他文件）
- [ ] 长度符合建议范围（500-2500 字）
- [ ] 无重复内容（通过全局搜索确认）
- [ ] 已在 README.md 更新目录
- [ ] 已在 CHANGELOG.md 记录

### 6.2 修改文件前检查

- [ ] 确认影响范围（使用全局搜索找出引用位置）
- [ ] 评估是否需要同步修改其他文件
- [ ] 确认不违反 `docs/Design-Principles.md`
- [ ] 测试修改后输出一致性（对比 example/）

### 6.3 提交前检查

- [ ] Commit Message 符合规范
- [ ] 相关文档已同步更新
- [ ] CHANGELOG.md 已更新
- [ ] 版本号已正确调整（如需要）

---

## 7. 协作开发规范

### 7.1 分支命名

```
feature/[功能名]   ← 新功能开发
fix/[问题描述]     ← Bug 修复
docs/[文档名]      ← 文档更新
refactor/[模块名]  ← 重构
```

### 7.2 Pull Request 规范

**PR 标题**：
```
[类型] 简短描述

示例：
[Feature] 新增债券分析 SOP
[Fix] 修正 DCF 模型中的 WACC 计算错误
[Docs] 完善维护指南中的版本管理章节
```

**PR 描述模板**：
```markdown
## 变更类型
- [ ] 新功能
- [ ] Bug 修复
- [ ] 文档更新
- [ ] 重构
- [ ] 其他

## 变更说明
[详细描述变更内容]

## 影响范围
- 修改文件：xxx.md, yyy.md
- 影响模块：sop / knowledge / templates
- 向下兼容：是 / 否

## 测试验证
- [ ] 已使用 example/ 中案例验证输出一致性
- [ ] 已更新相关文档
- [ ] 已更新 CHANGELOG.md

## 关联 Issue
Closes #123
```

### 7.3 Code Review 要点

Review 时重点检查：
- 是否违反设计原则（DRY / 模块化）
- 文件命名是否规范
- 引用关系是否清晰
- 是否有重复内容
- CHANGELOG 是否已更新

---

## 8. 故障排查指南

### 8.1 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| Agent 输出格式错乱 | templates/ 与 sop/ 不匹配 | 检查 sop/ 中调用模板的步骤 |
| 知识召回失败 | knowledge/ 文件名变更但 sop/ 未更新 | 全局搜索旧文件名，批量替换 |
| 循环引用 | A 引用 B，B 引用 A | 提取公共部分到 C |
| 输出质量下降 | system/ 原则被违反 | 回滚到上一稳定版本，重新评估变更 |

### 8.2 回滚流程

```bash
# 查看版本历史
git log --oneline

# 回滚到指定版本
git checkout v1.0.0

# 或创建新分支基于旧版本
git checkout -b hotfix/rollback-to-v1.0 v1.0.0
```

---

## 9. 发布流程

### 9.1 发布前准备

```
1. 确认所有 PR 已合并到 develop 分支
2. 更新 CHANGELOG.md，添加版本号与发布日期
3. 更新 README.md 中的版本号
4. 运行完整测试（使用 example/ 验证所有场景）
5. 合并 develop → main
```

### 9.2 正式发布

```bash
# 在 main 分支
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin main --tags
```

### 9.3 发布后

- 在 GitHub Releases 中创建 Release Note
- 附上 CHANGELOG 中对应版本的内容
- 通知用户更新（如有社区）

---

## 10. 贡献指南（面向外部贡献者）

### 10.1 贡献流程

```
1. Fork 本仓库
2. 创建功能分支（feature/xxx）
3. 按照本文档规范开发
4. 提交 PR 到 develop 分支
5. 等待 Review
6. 合并后自动进入下个版本
```

### 10.2 贡献类型

欢迎以下类型的贡献：
- 新增行业分析框架
- 优化现有 SOP 流程
- 补充范例（example/）
- 修正错误或改进文档
- 提出设计改进建议

### 10.3 不接受的贡献

- 破坏模块化原则的变更
- 引入外部依赖（如 Python 脚本、数据库）
- 未经讨论的大规模重构

---

*本文档最后更新：2026-06-30*
