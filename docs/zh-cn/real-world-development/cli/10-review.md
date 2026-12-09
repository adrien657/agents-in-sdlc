---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的完整工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选问题。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选问题开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现功能，并在 Interactive 模式下检查结果。
- 使用自定义说明指导代理，自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并用它在真实浏览器中检查筛选功能。
- 创建并选择质量保证（QA）自定义代理，评估要求、覆盖率、技能结果和浏览器证据。
- 检查完整的筛选功能更改，并授权 Agent Merge 合并筛选功能 PR。
- 探索用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 交付的功能

本工作坊有两个 PR 阶段，每个阶段都从更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流**：实现筛选功能、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建其 PR，你一直使用同一对话和分支。为了简化工作坊，我们把这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 代理会将这些结果与要求和测试覆盖率检查结果汇总起来，然后再创建 PR。

新增测试应解决实际缺口；QA 运行后无需添加测试，也可能是合理结果。授权合并前，请检查代码和证据。更改代码后，应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义了技能、创建了 QA 配置并设置了 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求进行调整。说明定义标准，技能描述可重复执行的任务，自定义代理定义专门角色，MCP 服务器连接外部工具。请检查实际更改和工具结果，而不只是代理的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 先考虑方案，使用 **Interactive** 参与专注的小型更改，使用 **Autopilot** 处理范围明确的任务。日常修改可选择速度较快的模型；复杂工作则选择能力更强的模型。

上下文仍与基础设施同样重要。清晰说明要构建**什么**、**为什么**要构建，以及**如何**构建，会显著影响输出。

## 深入探索

你已完成核心工作流。还可以进一步了解以下 CLI 功能：

- 使用 `/review` 请求代码审查代理分析更改。
- 使用 `/rubber-duck` 讨论问题并获取另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot 云端代理。

## 后续步骤

提升工具使用能力的最佳方法就是继续使用它！可以用它编写生产代码、兴趣项目，或构思多年的小应用。与团队分享经验，也向团队成员学习。最后，继续探索文档。

如果想从终端继续扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他开发环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot 云端代理工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
