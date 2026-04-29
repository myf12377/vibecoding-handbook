# Alice Memory v2.0 — 项目完整复盘

按项目推进的自然时序，逐阶段回顾做了什么、用到了什么约束、缺了会怎样。

---

## 阶段一：需求分析与架构设计

做什么：理解用户需求、设计三层记忆架构、制定 9 次迭代计划。

**关键产出：**
- 接口冲突登记表（MemorySettings → PluginConfig 逐模块映射）
- 依赖拓扑图（明确模块初始化顺序）
- 9 次迭代划分（A0→C3，按依赖关系串行）

**嵌入的约束：**
- Plan Mode：探索阶段不允许编辑，强制想清楚再动手
- 清单前置：改代码前先列清改动范围
- CLAUDE.md 架构节：写清依赖拓扑和模块边界

**如果没有：** 编码到一半发现接口不兼容，返工成本是单模块改动的 3-5 倍。

---

## 阶段二：迭代编码（A0→C3）

做什么：逐模块迁移、逐个迭代推进，每次只改一个模块。

**关键产出：**
- 每个模块的 CLAUDE.md（API 边界 + 状态标注）
- 完整的测试覆盖（从 0 到 89 项）
- 每迭代一个独立 git commit

**嵌入的约束：**
- TodoWrite：同一时间只能一个 in_progress
- 禁止域：通过 CLAUDE.md 标注"不动"区域
- ruff check + pytest：每次改动必须通过
- git checkpoint：每迭代一次备份，可回退

**如果没有：**
- 无禁止域 → 模型顺手改 migration 模块（发生过）
- 无 git checkpoint → 热修复改崩无法回退
- 无全量测试 → storage 改动无声破坏 compressor 测试

---

## 阶段三：实机验证

6 步闭环协议，详见 [03-real-machine-testing.md](../checklists/03-real-machine-testing.md)。

核心逻辑：部署加载 → 触发验证 → 差异诊断 → 修复适配 → 回归确认 → 记录归档（自进化：新差异类型追加到环境基线清单）。

**关键产出：**
- 发现 umo 参数缺失 / LLMResponse 类型 / stop_event / zip 路径
- 建立环境基线清单（自进化机制）
- Bug 分级分流（阻塞/严重/一般）

---

## 阶段四：文档同步

做什么：根 CLAUDE.md + 模块 CLAUDE.md + README 分角色维护。

**关键产出：**
- 根 CLAUDE.md：项目结构、依赖拓扑、调试日志、钩子系统
- 模块 CLAUDE.md：公开 API、边界、状态
- README：安装、配置、命令、调度、数据管理

**嵌入的约束：**
- 三分法：what/why/how 物理隔离，不重复
- 状态标记："重构中"→"已完成"的切换时机
- 文档更新与代码改动同一次 commit

**如果没有：** 文档与代码脱节，新开发者靠读源码理解项目——效率损失 60%。

---

## 阶段五：部署与交付

做什么：执行打包部署，约束条件已在架构阶段预定义，本阶段只执行不发现。

**关键产出：**
- result/ 目录（成品副本，不含测试、CLAUDE.md、缓存）
- requirements.txt（chromadb 唯一依赖）
- metadata.yaml（display_name、astrbot_version、support_platforms）

**嵌入的约束：**
- 约束条件在阶段一 1.10 交付约束预定义中识别
- zip 必须正斜杠 + 根目录层（AstrBot 解析要求）
- 删除旧插件实例后再安装（避免残留冲突）
- 检查文件权限（chroma 目录 readonly 导致写失败）

**如果没有：** 约束未提前定义 → 部署阶段发现新问题 → 边部署边修 → 效率低、风险高。

---

## 后记：逆向验证法

v2.1.0 审计发现四个问题（死代码、时区遗漏、JSON 语法错误、配置冗余），根因是缺少系统性的验证步骤。以下四个通用方法可预防同类问题。

### 方法一：配置→代码逆向追踪

**原则**：每个配置字段必须有明确的消费者。无消费者 = 死代码。

```
配置字段 X 存在 → grep "X" 全库 → 谁读取 X？→ 读取后代码路径是否被执行？→ 无执行路径 = 死代码
```

**适用场景**：改配置 schema 后、清理冗余字段时。

### 方法二：全库模式扫描

**原则**：修一处 bug 模式后，必须扫全库同类代码。

```
修了一处 timezone.utc → grep -rn "timezone.utc" 全库 → 逐个判断是否同一问题
```

**适用场景**：修完一个 bug 后、发现某类模式有缺陷时。

### 方法三：文件格式验证

**原则**：部署前用目标语言的 parser 验证所有数据文件。

```bash
python -c "import json; json.load(open('config.json'))"
python -c "import yaml; yaml.safe_load(open('config.yaml'))"
```

**适用场景**：任何涉及 JSON/YAML/配置文件的改动后。

### 方法四：Docstring 数据流声明 + AI 自动维护

**原则**：关键函数在 docstring 中声明调用链和数据流向。AI 改代码时同步更新声明（参照顶部状态栏 AI 维护机制）。

```python
async def _l3_merge(self) -> None:
    """L3 月度合并。
    调用链: Scheduler._l3_merge → VectorStore.find_similar_by_content
           → Analyzer.merge_content → VectorStore.merge_memories
    数据: L3 元数据 → 相似度比较 → 合并后内容 → 覆写 L3 存储
    """
```

**适用场景**：函数调用链跨 2 个以上模块时、数据流向非显而易见时。

**AI 维护规则**：改函数签名/调用关系后，同步更新 docstring 中的数据流声明。如同 `04-documentation.md` 中顶部状态横幅的 AI 自动维护机制。

---

## 配套检查清单

每个阶段对应一份 checklist，在 `.claude/checklists/` 目录下：

| 阶段 | 文件 |
|------|------|
| 需求分析与架构设计 | [01-architecture-design.md](../checklists/01-architecture-design.md) |
| 迭代编码 | [02-iteration-coding.md](../checklists/02-iteration-coding.md) |
| 实机测试 | [03-real-machine-testing.md](../checklists/03-real-machine-testing.md) |
| 文档同步 | [04-documentation.md](../checklists/04-documentation.md) |
| 部署与交付 | [05-deployment.md](../checklists/05-deployment.md) |

使用方式：开始一个阶段前，打开对应 checklist 逐项执行。

---

## 待定议题：哪些适合做成 Hooks

### 议题 1：测试失败后通过差异筛查来问三问

- ❌ 三问（数据流/依赖/边界）本身不适合 hook——需要人的判断，无法自动化
- ✅ Hook 可以做的：pytest 失败时**自动生成 diff**（当前代码 vs 上次正常 commit），作为人的判断素材
- **结论：半自动。Hook 产素材，人做判断。**

### 议题 2：编码规则中嵌入"三问"

- ❌ 不是 hook 场景，是 checklist 规则
- 应该在每次改动前，AI 自问：数据流变了吗？依赖变了吗？边界变了吗？
- **结论：放入 02-iteration-coding 的 Pre-flight Check 环节**

### 议题 3：2 次失败后自动 rewind

- ❌ Hook 无状态——不知道"这是第几次尝试修复同一问题"
- ❌ rewind 是人的决策，不应自动化
- **结论：保留在 human engineer manual 中，作为人的操作指南**

### 总结

| 提案 | 适合 Hook？ | 归属 |
|------|-----------|------|
| 测试失败 → 三问 | ❌ 三问需人判断 | Checklist + 自动 diff hook（待设计）|
| 编码规则加三问 | ❌ 非 hook 场景 | Checklist Pre-flight |
| 2 次失败 rewind | ❌ 需人决策 | Human Engineer Manual |

| 原则 | 体现 |
|------|------|
| 先问后禁 | 让模型先列改动计划，你再划禁止域 |
| 说明 vs 指令 | "已完成"比"重构中"更有效抑制模型修改冲动 |
| 清单前置 | 5 项正交，每项不同维度，用 □ 不可跳过 |
| 约束随阶段变化 | 架构期语义约束 → 编码期工具约束 → 部署期流程约束 |
