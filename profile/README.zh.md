# OpenAgenticSecurity

> **面向自主软件与 Agent 系统的工程体系及可信验证。**

[English](README.md) | **中文** · [组织官网](https://openagenticsecurity.github.io/)

我们把问题分成三个部分：**Coding Agent 如何交付变更？生产 Agent 如何可靠运行并安全地产生外部效果？哪些证据真正支持上述声明？** 我们提供模型无关的工程实践、确定性的候选检查和明确的能力边界。

## 按需求选择入口

| 你希望…… | 从这里开始 | 第一个有效结果 |
|---|---|---|
| 让 Coding Agent 的变更可审核，防止自证合并 | [agentic-sdlc](https://github.com/OpenAgenticSecurity/agentic-sdlc) · [采用指南](https://github.com/OpenAgenticSecurity/agentic-sdlc/blob/main/docs/adoption-and-quality.zh.md) | 审计现有仓库、初始化最小 Profile、运行一次负向 Gate |
| 设计能够处理副作用、重启、多租户和 Tool 授权的生产 Agent | [production-agent-patterns](https://github.com/OpenAgenticSecurity/production-agent-patterns) · [快速开始](https://github.com/OpenAgenticSecurity/production-agent-patterns/blob/main/docs/quickstart.zh.md) | 复现故障、选取 Pattern、在自己的 Adapter 中验证 |
| 评价前端 UI 和产品体验 | 为自己的项目增加可选的设计/可用性质量通道 | 区分客观缺陷、任务结果和主观审美 |

## 两个项目如何协作

- **Delivery：** `agentic-sdlc` 管理由 Coding Agent 参与开发的软件如何交付。
- **Runtime：** `production-agent-patterns` 记录 Agent 系统的生产故障、修复方法和验证程序。
- **Assurance：** 有意义的可信声明需要目标和版本、前置假设、授权行为、独立观察及明确的不确定性。候选本地检查不是受保护的外部控制。

两个公开仓库可以独立使用，也可以组合使用。它们不替代模型供应商、生产 Agent Framework、完整安全扫描器，或组织自己的分支保护与运行控制。

## 成熟度与证据

我们明确区分 `PASS`、`FAIL`、`UNKNOWN` 和 `NOT_RUN`。Runtime Pattern 主要来自一个生产环境，不能据此声称普适认证。欢迎可复现的故障报告、不同技术栈的 Binding、独立技术审查与测试。

**目标不是让 Agent 更有自信地声称“已经完成”，而是让人清楚知道究竟验证了什么。**
