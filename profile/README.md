# OpenAgenticSecurity

> **Engineering and assurance for autonomous software and agent systems.**

**English** | [中文](README.zh.md) · [Organization website](https://openagenticsecurity.github.io/en.html)

Our work separates three questions: **How should a coding agent ship changes? How should a production agent survive and behave safely? What evidence supports either claim?** We publish focused, model-independent engineering guidance, deterministic candidate checks, and explicit limitations.

## Choose your starting point

| You want to… | Start here | Your first useful result |
|---|---|---|
| Keep coding-agent changes reviewable and avoid self-certified merges | [agentic-sdlc](https://github.com/OpenAgenticSecurity/agentic-sdlc) · [adoption guide](https://github.com/OpenAgenticSecurity/agentic-sdlc/blob/main/docs/adoption-and-quality.md) | Inspect your repository, bootstrap a minimal profile, and exercise a negative gate |
| Build an agent runtime that handles external effects, restarts, tenants and tool authorization | [production-agent-patterns](https://github.com/OpenAgenticSecurity/production-agent-patterns) · [quickstart](https://github.com/OpenAgenticSecurity/production-agent-patterns/blob/main/docs/quickstart.md) | Reproduce a failure, select a pattern, and validate it in your own adapter |
| Evaluate UI and product experience | Add a product-owned optional design/usability lane | Distinguish observable defects, task outcomes and subjective judgments |

## How the projects fit together

- **Delivery:** `agentic-sdlc` governs changes to software produced with coding agents.
- **Runtime:** `production-agent-patterns` records production failures, fixes and verification procedures for the agent system itself.
- **Assurance:** a trustworthy claim requires an identified target and revision, stated assumptions, an authorized action, independent observation and explicit uncertainty. A local candidate test is not a protected external control.

Use the two public repositories independently or together. They do not replace a model provider, a production agent framework, a full security scanner, or your organization’s own branch protection and operational controls.

## Maturity and evidence

Our project material deliberately distinguishes `PASS`, `FAIL`, `UNKNOWN` and `NOT_RUN`. The runtime pattern catalog is drawn primarily from one production environment; its statements should not be treated as universal certification. We welcome reproducible failure reports, alternate-stack bindings, critical reviews and independent tests.

**The goal is not to make agents claim that everything is done. It is to make the scope of what has actually been verified clear.**
