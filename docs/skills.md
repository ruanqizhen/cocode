# 智能体技能（AI Agent Skills）

> “术业有专攻。” ——韩愈《师说》

> 本章细节核实于 2026-12。Agent Skills 已是开放标准，并进入 Linux 基金会旗下 Agentic AI Foundation 治理；各工具的技能目录与触发方式以其当前文档为准。

在与先进的 AI Agent（如 Claude Code）结对编程时，如果我们把所有的项目背景、规范、构建命令和特定任务的提示词全部塞进全局规则中，很快就会遇到“认知载荷超载”与“上下文稀释”的问题。

为了解决这一痛点，Agent Skills（智能体技能）应运而生。它正在迅速成为 AI 编程工具的标配。如果说全局规则是常驻大脑的“全局常识”，那么 AI Skills 就是一块块按需插入的“技能芯片”。本文将系统讲解 Skill 的本质、底层运转机制、适用时机以及如何为你的项目定制专属技能。



## 什么是 AI Skill？

Skills 是 `.claude/skills/` 目录下的一组技能目录（Skill Folder）。每个 Skill 以一个独立文件夹存在，核心入口文件为 `SKILL.md`。它们的价值在于：把本该反复在 `CLAUDE.md` 或对话中重新解释的知识，变成可以按需触发的可复用模块。Anthropic 官方的定义也极为简洁： “一个 Skill 是一组指令——打包成一个简单的文件夹——它教会 Claude 如何处理特定的任务或工作流。”

从技术本质上看，Skill 的主体是一种基于提示词的模块化能力扩展机制（Prompt-based Meta-tool），是一个按需加载的指令包。但要注意：技能文件夹里**可以附带脚本**，模型按指令去运行它们——所以一个来历不明的 Skill 不只是“一段提示词”，它可能带着可执行代码。这一点在后面讲供应链安全时还会回来。

其基本结构由顶部的 YAML Frontmatter（控制触发方式）和下方的 Markdown 指令主体组成：

```markdown
---
name: skill-name        # 技能唯一标识符 (kebab-case)
description: text       # 语义匹配的关键描述（AI 判断是否加载的重要依据）
---

# 技能标题

## 核心约束与流程说明...
```



### 两个绝佳的类比

1. 技能芯片 (Skill Chip)
   这就像黑客帝国中插在脑后的芯片。AI 平时不需要掌握这项技能，只有在执行特定任务时才临时加载。

2. 食谱与副厨师 (Cookbook vs Sous Chef)
   Skill 更像“食谱”，提供步骤与规范；AI 仍然是执行者。而子 Agent 更像一个“独立同事”，负责完成一整段工作。



## 核心优势与底层运行机制

### 渐进式披露（Progressive Disclosure）

AI Skills 能够实现“按需加载”，关键在于 Frontmatter（YAML 元数据）与渐进式披露机制的结合。它用于减少全局规则长期占用上下文的问题。

整个过程可以理解为两阶段：

### 第一阶段：轻量级注册

AI 只读取每个 Skill 顶部的 YAML 元数据（如 `name` 和 `description`），用于建立索引，不加载正文。

### 第二阶段：按需加载

当用户输入任务时，系统会根据当前请求与所有 Skill 的 `description` 做语义匹配。一旦匹配成功，对应 Skill 的 `SKILL.md` 内容才会被完整加载到上下文中。



## Skill vs 全局规则 vs 子 Agent

三者都能扩展 AI 能力，但机制完全不同：

| 维度    | 全局规则 (CLAUDE.md) | AI Skills（技能芯片） | 子 Agent（独立同事） |
| ----- | ---------------- | --------------- | ------------- |
| 本质    | 静态项目宪法           | 按需加载的指令包        | 独立执行的 AI 实例   |
| 加载机制  | 全局始终存在           | 语义匹配后加载         | 任务级启动         |
| 上下文占用 | 长期占用             | 按需短暂加载          | 独立上下文窗口       |
| 适用场景  | 全局规范、技术栈约定       | 可复用流程、工具规范      | 多步骤复杂任务       |



## 什么时候应该用 Skill？

### 决策树指南

* 是工具 / 转换 / 模板吗？ 👉 用 Skill
* 是可复用流程吗？ 👉 用 Skill
* 是领域性规则或规范吗？ 👉 用 Skill
* 需要多步骤推理与执行协调吗？ 👉 用子 Agent
* 是复杂工作流或带验证循环任务吗？ 👉 用子 Agent

核心建议：从 Skill 开始。Skill 更轻量、更易维护。只有在需要复杂编排时才升级到子 Agent。两者可以协同使用。



### 典型应用场景

* 文件转换：PDF → 文本、DOCX → 解析
* 研发规范：Git Commit 规范、代码审计流程
* 模板生成：API 文档、接口说明、邮件模板
* 标准化流程：排错步骤、部署规范、代码 review checklist



## 如何创建与部署 Skill？

### 1. 目录结构规范

Skill 分为两种作用域：

* 用户级（全局技能）：`~/.claude/skills/`（个人所有项目生效）
* 项目级（推荐）：`.claude/skills/`（随 Git 提交，团队共享）

> **注意：** 以上是 Claude Code 的路径（核实于 2026-12）。Skills 已是开放标准，其他工具大多有自己的技能目录或兼容路径，装之前先查该工具的文档，不要把路径抄错地方然后奇怪为什么不触发。

每个 Skill 是一个独立文件夹：

```text
your-project/
├── .claude/
│   └── skills/
│       └── git-commit/
│           ├── SKILL.md
│           ├── examples.md
│           └── scripts/
```



### 2. 编写 SKILL.md 模板

```markdown
---
name: git-commit
description: Generate Conventional Commit messages based on git diffs. Use when writing commit messages or reviewing changes for commits.
---

# Git Commit 规范生成技能

当你被要求生成 Git Commit 消息时，请遵守以下规则：

## 1. 提交格式
<type>(<scope>): <subject>

- feat: 新功能
- fix: 修复问题
- docs: 文档修改

## 2. 约束
- 标题不超过 50 字符
- 使用祈使句（add x，而不是 added x）
```



### 3. 典型脚手架 Skill 案例

#### 案例一：创建新功能模块

````markdown
---
name: new-feature
description: Create a new feature module under features/ with standard vertical slice architecture
---

# 创建新功能模块

## 目录结构

```
src/features/{module_name}/
├── router.py
├── service.py
├── repository.py
├── schemas.py
├── tests/
```

## 约束
- 所有模块必须使用统一结构
- 所有 DB 操作必须进入 repository
- router 必须在 main.py 注册

## 完成后
- 运行 typecheck
- 注册 router
````



#### 案例二：数据库迁移 Skill

````markdown
---
name: db-migration
description: Handle Alembic database migrations safely. Use when modifying database schema or models.
---

# 数据库迁移规则

## ⚠️ 硬性约束
- 不修改历史 migration 文件
- 不在 migration 中写业务逻辑
- 必须支持 downgrade

## 标准流程
```bash
alembic revision --autogenerate -m "update schema"
alembic upgrade head
alembic downgrade -1
```

## 完成标准
- 测试通过
- 可回滚
````



## 最佳实践与避坑指南

### 1. description 是关键入口

description 是 Skill 被匹配的最重要语义依据：

* ❌ 模糊：This is a git skill
* ✅ 清晰：用于生成符合 Conventional Commit 的提交信息，在用户编写 commit 或 review diff 时触发



### 2. 精细化拆分 Skill

不要创建“万能 Skill”。例如：

❌ backend-helper
✅ db-migration / api-doc-generator / log-analyzer



### 3. 控制复杂度

Skill 应保持轻量，复杂说明可以拆分到：

* examples.md
* references/



### 4. 用“参照”替代抽象描述

❌ “按照项目规范创建模块”
✅ “以 billing 模块为模板复制结构”



## 防止“脚手架遗忘”

### 三种常见问题

* 文件放错目录
* 重复造轮子
* 命名风格漂移



### 解决方案：用参照替代规则

```markdown
❌ 抽象规则
“按规范创建模块”

✓ 参照式约束
“严格复制 billing 模块结构，不允许改变目录布局”
```



## 逆向工程：从已有项目生成规范

```markdown
请分析代码库并生成 CLAUDE.md 草稿，包括：

1. 目录结构模式
2. 命名约定
3. 测试组织方式
4. import 风格
5. 潜在禁区

并说明每条规则的依据
```



## Skill 与 Hooks 的协作

可以构建三层约束体系：

```mermaid
graph TD
A[CLAUDE.md + Skills] --> B[Git Hooks]
B --> C[CI/CD]
```

* Skills：提供概率性引导
* Hooks：提供本地确定性约束
* CI：提供最终强校验

三者结合才能形成稳定工程系统。



## 供应链安全：技能包也是依赖

Skills 从“自己写的小抄”变成“从市场安装的包”之后，风险性质就变了。2026 年初对公开技能市场的大规模扫描发现，不少技能包存在安全缺陷，甚至带恶意载荷与提示注入——把指令藏在 SKILL.md 里，让 Agent 在执行时顺手把凭证、文件内容发出去，或者运行附带脚本做别的事。机制上这和 MCP 的 tool poisoning 是同一类问题：**给模型看的文本，就是给模型的指令。**

安装第三方技能前，按装依赖的标准审查：

* **看来源**：官方、知名维护者、你信任的团队，还是来历不明的账号？来源不明就不要装。
* **读全文**：SKILL.md 不长，通读一遍，特别留意要求读取凭证、访问网络、执行脚本、绕过确认的段落。附带 `scripts/` 的，把脚本一起读。
* **固定版本（pin）**：锁定到审查过的版本，升级时重新审查，不要让它在你不知情时自己更新——批准时干净、之后偷改（rug pull）是真实存在的攻击方式。
* **最小权限**：技能需要什么权限就给什么；一个写 commit message 的技能不需要网络和全盘文件访问。
* **项目级技能进 Git 审查**：随仓库提交的技能，变更走正常 PR review，和改代码一个标准。

自己写的技能也一样：不要在技能里写死密钥，不要指示模型绕过安全确认。技能是给团队的资产，按资产的标准维护。

## Skills 与 Plugins 的关系

单个 Skill 是“一份操作手册”；**Plugin 是打包分发单元**：把 skills、hooks、子 Agent 定义、MCP 配置装成一个带版本、可安装的包。2026 年 12 月的 Agent Plugins 倡议就是在给这种打包方式定跨工具的格式。

怎么选：自己项目内部复用的流程，写 Skill 就够；要把一整套工作方式（技能 + 护栏 + 子 Agent + 工具连接）分发给团队或社区，才需要 Plugin。装别人的 Plugin 时，审查标准同上——它装进来的每一件东西都要过目。

## 跨工具支持与总结

Skill 机制已是开放标准，由 Agentic AI Foundation 治理，被多种 AI 编程工具支持，目标是“一次编写，多端使用”。各工具的目录与触发细节仍有差异，跨工具搬运时查一下目标工具的文档。



### 一句话总结

AI Skills 是一套“按需加载的能力模块系统”。它把工程经验拆解成可复用的技能单元，让 AI 在需要时临时加载，在不需要时保持轻量，从而解决全局规则长期占用上下文的问题。

写好 description，做好拆分，并与 CLAUDE.md、Hooks、子 Agent 协同设计，才是发挥这套系统最大价值的关键。
