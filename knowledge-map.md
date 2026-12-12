# 技术知识地图

## 总体结构

本知识库把技术问题分成五个相互连接的领域：

| 领域 | 核心对象 | 主要判断 |
| --- | --- | --- |
| 光通信 | 光链路、收发器、管理接口与诊断 | 信号如何传输，性能余量在哪里，故障位于哪一层 |
| AI 与 Agent | 模型、上下文、工具、记忆与评估 | 能力边界是什么，如何形成可靠闭环 |
| 软件架构 | 领域边界、依赖、数据与运行系统 | 变化如何隔离，故障如何限制，系统如何演进 |
| 测试技术 | 风险、证据、判定与反馈 | 测什么、如何证明、失败如何定位 |
| 产品与技术方法论 | 问题、价值、决策与交付 | 为什么做、做什么、怎样验证价值 |

知识工程横跨所有领域，负责证据、去重、检索和生命周期。

## 跨域关系

- 光通信系统的管理与测试依赖软件架构；链路诊断需要测试技术中的测量、基线和证据链。
- AI/Agent 是一种受概率影响的软件能力，其可靠落地依赖架构边界、测试评估和产品价值验证。
- 测试平台既是软件系统，也是质量运营系统；它连接现场事实、技术诊断和产品改进。
- 产品方法论决定“值得解决的问题”，架构与测试决定“能否长期可靠地解决”。

## 建议学习路径

### 光通信路径

[基础与链路模型](knowledge/optical/fundamentals-and-link-model.md) → [收发器与调制](knowledge/optical/transceivers-and-modulation.md) → [链路预算与性能](knowledge/optical/link-budget-and-impairments.md) → [模块管理接口](knowledge/optical/optical-module-management-overview.md) → [诊断方法](knowledge/optical/diagnostics-and-troubleshooting.md)

### AI/Agent 路径

[基础与能力边界](knowledge/ai-agent/foundations-and-capability-boundaries.md) → [检索增强生成](knowledge/ai-agent/rag-and-knowledge-grounding.md) → [Agent 架构](knowledge/ai-agent/agent-architecture.md) → [评估、安全与治理](knowledge/ai-agent/evaluation-safety-and-governance.md)

### 工程路径

[架构原则](knowledge/software/architecture-principles.md) → [架构决策与边界](knowledge/software/architecture-decisions-and-boundaries.md) → [分布式可靠性](knowledge/software/distributed-systems-reliability.md) → [测试策略](knowledge/testing/test-strategy-and-levels.md) → [产品发现与需求](knowledge/product-methodology/discovery-and-requirements.md)

## 常用跨域入口

- 不确定问题在哪一层：先看[系统化诊断](knowledge/testing/diagnostic-reasoning.md)。
- 需要做技术选型：看[架构决策与边界](knowledge/software/architecture-decisions-and-boundaries.md)和[技术决策与演进](knowledge/product-methodology/technical-decisions-and-evolution.md)。
- 需要引入 AI：看[Agent 架构](knowledge/ai-agent/agent-architecture.md)和[评估、安全与治理](knowledge/ai-agent/evaluation-safety-and-governance.md)。
- 需要建立质量闭环：看[测试平台能力模型](knowledge/testing/testing-platform-concepts.md)和[度量与质量闭环](knowledge/testing/measurement-and-quality-loop.md)。
