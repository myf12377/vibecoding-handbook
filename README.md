# VibeCoding Handbook

这是一套通用的 Vibe Coding 方法论教材——从 Alice Memory 项目的完整开发经验中提炼，标准化为 5 个阶段的协作流程。

## 适用人群

**第一次用 AI 写代码的人。** 你不知道在 AI 说"我来写代码"之后自己该做什么、什么时候该干预、出了错怎么处理。

## 核心理念

1. **你是决策者，AI 是执行者。**—— 任何"做不做"、"到此为止"的问题，只有你能回答。
2. **AI 执行 → 你判断 → AI 继续。** —— 每个阶段都是这个循环。
3. **AI 能回答的问题，让 AI 去回答。** —— 你的精力留给决策，执行细节交给 AI。

## 文件结构

```
├── manual/
│   └── 00-human-engineer-manual.md      ← 主教材（先读这个）
├── checklists/
│   ├── 01-architecture-design.md         ← 阶段一：需求分析与架构设计
│   ├── 02-iteration-coding.md           ← 阶段二：迭代编码
│   ├── 03-real-machine-testing.md       ← 阶段三：实机验证
│   ├── 04-documentation.md              ← 阶段四：文档同步
│   └── 05-deployment.md                 ← 阶段五：部署与交付
├── templates/
│   ├── root_CLAUDE.md                   ← 根 CLAUDE.md 模板
│   └── module_CLAUDE.md                 ← 模块 CLAUDE.md 模板
└── reference/
    └── workflow-constraint-tools.md      ← 全流程复盘参考
```

## 使用方法

### 搭配 Claude Code 使用

将本教程文件放入项目 `.claude/` 目录下，在 CLAUDE.md 中引用即可。

### 搭配其他工具（Codex / Cursor / Copilot 等）

将文件放入项目任意目录（如 `docs/` 或 `.handbook/`），然后咨询当前 AI 工具：
"这个工具有没有类似 .claude/ 的知识文件约定？我应该把 checklists 和手册放在哪里？"

> **原则：AI 能回答的问题，让 AI 去回答。** 不知道当前工具的约定目录？直接问它。

### 独立阅读

不配置到项目中，直接打开 `manual/00-human-engineer-manual.md` 开始学习。

## 从哪里开始

1. 读 `manual/00-human-engineer-manual.md` 第一章，了解 5 阶段总览
2. 对照你的项目状态，找到当前所处的阶段
3. 打开对应阶段的 checklist 开始执行

## 许可

MIT
