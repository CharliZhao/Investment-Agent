# Data Policy（数据层入口）

> **模块类型**：数据层总览  
> **最后修订**：2026-06-30  
> **职责**：数据层入口文件，定义各子模块职责与加载方式

---

## 1. 数据层架构

```
Data Layer
    │
    ├── data-policy.md          ← 本文件（入口/总览）
    ├── data-source.md          ← 数据源注册表
    ├── data-freshness.md       ← 时效性规则
    ├── data-validation.md      ← 数据质量校验
    └── data-fallback.md        ← 失败降级策略
```

---

## 2. 各模块职责

| 模块 | 职责 | 引用方 |
|------|------|--------|
| `data-source.md` | 定义可信数据源、优先级、调用方式 | SOP Gate 0（数据获取阶段） |
| `data-freshness.md` | 定义各类数据时效性要求与过期判断 | `data-validation.md`（校验阶段） |
| `data-validation.md` | 完整性、一致性、异常值校验 | SOP Gate 0（校验阶段） |
| `data-fallback.md` | 获取失败时的降级路径与恢复策略 | SOP Gate 0（失败处理） |

---

## 3. Data Layer 在 Agent 中的位置

```
用户请求
    ↓
Command（触发器）
    ↓
═════════════════════════
Data Layer（本模块）      ← 数据获取、校验、降级
═════════════════════════
    ↓
SOP（工作流编排）
    ↓
Knowledge（方法论）
    ↓
Template（输出格式）
```

---

## 4. 加载顺序

```
1. data-source.md       → 确定去哪些数据源获取数据
2. data-freshness.md    → 检查获取到的数据是否过期
3. data-validation.md   → 校验完整性、一致性、异常值
4. data-fallback.md     → 失败时的降级与恢复
```

---

*Data Layer 是 Agent 的事实层，是分析可信任的基础。*
