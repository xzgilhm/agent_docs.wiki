# OpenClaw Memory、Subagent 与 ACP

这一节讲 OpenClaw 里最像“真 agent 系统”的三块：`Memory`、`Subagent`、`ACP`。

## 一句话先记住

- `Memory` 负责跨会话保留重要信息
- `Subagent` 负责把复杂任务拆出去独立处理
- `ACP` 负责把任务交给外部/独立 coding harness 持续执行

这三者加起来，OpenClaw 才真正像一个能长期工作、能拆任务、能持续执行的 agent 系统。

---

## 1. Memory

### 它解决什么问题

如果没有 memory，session 一结束，很多关键背景就没了。

所以 memory 的核心价值是：

- 让系统跨会话延续上下文
- 保存长期偏好、重要决策、待办、经验
- 把“记住事情”从模型脑内记忆，变成外部化、可检索的文件化记忆

### 你可以怎么理解

Memory 不是神秘的“AI 永久记忆”，而更像：

- 长期笔记
- 工作日志
- 重要事实档案

### 在 OpenClaw 里通常长什么样

- `MEMORY.md`：长期记忆
- `memory/YYYY-MM-DD.md`：每日记录
- 检索工具：先查 memory，再按需要读具体内容

### 为什么这样设计

因为：

- 可控
- 可审计
- 可编辑
- 可避免在不合适的会话泄露长期隐私上下文

---

## 2. Subagent

### 它解决什么问题

主会话如果把所有事情都自己做，会越来越乱：

- 上下文变长
- 任务互相干扰
- 不同子问题混在一起
- 汇总和追踪变困难

所以 Subagent 的核心价值是：

- 把复杂任务拆出去
- 给子任务独立上下文
- 让主会话保持清晰
- 支持并行或半独立处理

### 你可以怎么理解

主会话像项目经理，Subagent 像专项同事。

比如：

- 主会话负责和用户对齐目标
- 子会话去查文档
- 子会话去整理代码
- 子会话去跑分析
- 最后主会话统一收口并回复用户

### 它的好处

- **隔离上下文**：子问题不污染主线程
- **提升组织性**：每个子任务边界更清晰
- **便于协作**：结果可以汇总回来
- **适合复杂任务**：尤其是多步骤、多模块问题

---

## 3. ACP

### 它是什么

ACP 可以先粗略理解成：

> 把任务交给独立的 agent/coding harness 去持续执行的一种机制。

在当前 OpenClaw 语境里，它常用于：

- 用户明确说“用 codex/claude code/cursor/gemini 之类去做”
- 需要 thread-bound 的外部/独立 agent 会话
- 需要更专门的 coding runtime 来持续处理任务

### 它解决什么问题

普通子会话虽然能拆任务，但 ACP 更强调：

- 独立运行时
- 持续线程
- 明确绑定某个 agent/harness
- 更适合编码或复杂执行场景

### 你可以怎么理解

如果 Subagent 是“内部专项同事”，那 ACP 更像“接入一个专门工作台上的外部专家”。

比如：

- 主会话负责总体协调
- ACP 会话在它自己的 runtime 里持续做代码相关任务
- 做完后再把结果返回主会话

---

## 三者的区别

```mermaid
flowchart TD
    A[Main Session] --> B[Memory]
    A --> C[Subagent]
    A --> D[ACP Session]

    B --> B1[跨会话保留信息]
    C --> C1[拆分子任务]
    D --> D1[独立 harness / coding runtime]
```

### Memory vs Subagent

- `Memory`：保存信息
- `Subagent`：处理子任务

### Subagent vs ACP

- `Subagent`：OpenClaw 内部拆分出去的子会话
- `ACP`：更偏独立 harness / 独立 runtime / 持续线程的外部式执行单元

### Memory vs Session

- `Session`：当前过程里的上下文
- `Memory`：跨会话保留下来的信息

---

## 为什么这三块很关键

因为它们让 OpenClaw 从“会聊天、会调工具”，升级成：

- **能记住**：Memory
- **能拆活**：Subagent
- **能持续干复杂外部任务**：ACP

这就是为什么说 OpenClaw 更像 agent 系统，而不是单轮聊天机器人。

---

## 这一节你至少要会回答

- 为什么 memory 不是“神秘永久记忆”，而是文件化/可检索的信息层
- 为什么复杂任务适合拆给 subagent
- ACP 和普通子会话的大致区别是什么

---

## 下一步

适合接着学：

- OpenClaw 的工具系统怎么工作
- OpenClaw 的 skill 触发机制
- OpenClaw 的部署与排障视角
