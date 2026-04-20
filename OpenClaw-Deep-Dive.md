# OpenClaw Deep Dive

这一组笔记进入更技术、偏底层的 OpenClaw 学习视角。

前面的页面更像“把系统看懂”；这一组页面会开始回答：

- 一个请求到底是怎么在 runtime 里流动的？
- session 为什么是核心抽象？
- tool call 是怎么被约束、执行、回填的？
- subagent / ACP 为什么本质上是不同执行模型？
- gateway、node、provider、channel 分别处在系统哪一层？

---

## 建议阅读顺序

1. [Deep Dive 01：Runtime、Session 与 Tool Call Stack](OpenClaw-Deep-Dive-01-Runtime-Session-Tool-Call-Stack)
2. Deep Dive 02：Gateway、Node、Provider 与 Channel 分层
3. Deep Dive 03：Subagent 与 ACP 的执行模型
4. Deep Dive 04：Memory 检索与上下文装配
5. Deep Dive 05：权限、安全与审批流
6. Deep Dive 06：后台任务、detached work 与持久化执行

---

## 这一组和前面那组有什么区别？

前面那组偏“建立整体认识”：

- OpenClaw 是什么
- 核心组件有哪些
- 一次请求怎样从消息变成回复

这一组偏“系统内部实现视角”：

- runtime 内部有哪些稳定抽象
- 为什么 session 是系统中枢
- tool call 为什么不是“模型直接执行 shell”
- 为什么 ACP 和 Subagent 看起来像兄弟，实际上是不同 runtime 类型

如果把前面那组比作“产品视角 + 架构总览”，那这一组就是“执行引擎视角 + 系统骨架”。
