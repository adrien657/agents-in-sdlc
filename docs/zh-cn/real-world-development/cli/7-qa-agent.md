---
title: "第 7 课 - 创建并使用 QA 代理"
description: "创建一个 QA 自定义代理，将问题要求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中检查筛选体验。现在将这些能力整合到一个自定义代理中，并为其定义清晰的 QA 流程。

本课将介绍如何：

- 了解自定义代理如何配合说明、技能和 MCP 工具工作。
- 创建并检查可复用的质量保证配置。
- 选择 QA 代理，并根据筛选问题检查其发现。

## 场景

在创建拉取请求（PR）前，Tailspin Toys 希望统一检查要求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义代理可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义代理？

自定义代理是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明代理的用途、指令和可用工具。本工作坊中，你将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

本课程中使用的自定义项各有不同用途：存储库说明描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件则指导 Copilot 如何使用这些能力来评估要求并报告发现。QA 配置不会取代这些能力，也不需要另开对话。

## 创建 QA 配置

创建功能 PR 前，先让 Copilot 创建可复用的 QA 配置。该配置会定义 QA 执行的检查以及必须遵守的限制。

1. 返回 Codespace，并确认筛选功能对话处于 Interactive 模式。
2. 要求默认代理创建新的自定义代理：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新代理前，先检查其配置，确认 Copilot 捕获了预期的 QA 流程和限制。这样可以避免代理不完整，或在只要求验证时擅自更改功能。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 为可选项，但添加后代理会有清晰的显示名称。
3. 阅读代理说明，确认 QA 会从要求开始检查、遵循存储库说明、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会先询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏了上述职责或限制，请要求默认代理修改后再继续。

## 根据问题运行 QA

Copilot CLI 会在对话开始时加载项目代理。创建配置后，恢复同一筛选功能对话，然后选择 QA，使它能够使用已有的问题和计划上下文。

1. 使用以下提示启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚刚创建了代理，它可能不会显示在可用代理列表中。该命令仍会启用它。

2. 使用以下提示要求 QA 代理检查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 代理会开始工作。
4. 完成后，阅读它提供的报告。

## 总结和后续步骤

你已添加可复用的专门角色，并检查了它的工作。本课中，你：

- 了解了自定义代理如何配合说明、技能和 MCP 工具工作。
- 创建并检查了可复用的质量保证配置。
- 选择 QA 代理，并根据筛选问题检查其发现。

现在，实现、技能更新、QA 配置、测试和验证报告均已准备好接受检查。接下来，你将[整合这些内容到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
