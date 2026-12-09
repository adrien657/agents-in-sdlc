---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可在云端异步处理任务。你在 GitHub 上分配工作后，云端代理会在后台接手任务，探索存储库、进行更改并创建拉取请求；与此同时，你可以继续处理其他工作。

在接下来的练习中，你将添加云端代理会遵循的自定义说明，然后分配 GitHub 问题并让它实现功能。你还将检查并使用自定义代理来指导其工作方式，在代理仪表板中监控和引导会话，最后检查代理创建的拉取请求并根据结果迭代。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加云端代理将遵循的自定义说明 |
| [2. 云端代理][ex2] | 异步代理 | 将问题分配给 Copilot 云端代理 |
| [3. 自定义代理][ex3] | 专用代理 | 检查并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控并引导代理会话 |
| [5. 迭代][ex5] | 检查 | 检查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 拥有 GitHub 帐户，且订阅有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为帐户或组织启用 Copilot 云端代理

> [!TIP]
> 没有付费计划？经过验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊使用的代理、MCP、代码审查和 Copilot CLI 功能，因此可用它完成所有开发环境的练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Student、Pro、Pro+、Business 和 Enterprise 均可使用云端代理；只有 Copilot Free 计划不支持。在 Copilot Business 或 Enterprise 计划中，组织管理员必须先启用此功能。

> [!NOTE]
> 本练习不涉及 MCP。要了解如何将 MCP 服务器与 Copilot 配合使用，请参阅 [CLI 开发环境](../cli/)或 [VS Code 开发环境](../vscode/)。

## 开始使用

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
