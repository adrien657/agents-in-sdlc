---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、说明更新、技能更新、质量保证 (QA) 配置和测试都已保存在同一分支上。现在需要一起检查这些内容并创建拉取请求。你已经亲自合并了星级评分拉取请求 (PR)；这次将使用 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会把功能、说明更新、技能更新和 QA 代理拆分成几个独立的 PR。为了简化工作坊，我们在同一会话和分支中完成了整个筛选和质量工作流，并将所有更改放进这个 PR。

本课将介绍如何：

- 了解 Agent Merge 以及它如何自动管理合并流程。
- 检查完整的功能 PR 和验证证据。
- 完成检查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能工作流中，你使用 Copilot 规划、实现并验证了功能。现在，Tailspin Toys 希望自动化 PR 的后续工作，同时保留开发者对合并的控制权。

## 了解 Agent Merge

**Agent Merge** 可在 GitHub Copilot app 中自动完成合并拉取请求所需的剩余工作。启用后，应用会话会读取 PR 并处理阻塞项，例如修复失败的持续集成 (CI) 检查、回复审查意见，以及在需要时执行 rebase；GitHub 允许后，它会立即合并。该流程在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

到目前为止，你都是自行选择 **Merge pull request**。Agent Merge 可以代为处理，但它编辑代码和合并的能力仍需要你明确授权。授予合并权限前，请先检查允许执行的操作和代理完成的工作。

## 使用 Agent Merge 管理 PR

所有代码都已创建并检查完毕，现在让 Agent Merge 管理 PR 流程。

1. 使用代理选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会显示为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮，启动流程。只选择下拉菜单选项并不会开始处理。

Agent Merge 流程随即启动。它将：

- 使用标题和说明创建拉取请求。
- 如果会话从问题开始，则在 PR 正文中引用相关问题。
- 对目标分支执行 rebase，或处理潜在合并冲突。
- 监视 CI 流程，确保所有检查通过。
- 监视 PR 中其他开发人员或 Copilot 代码审查提供的反馈，并进行更新以解决意见。
- 可以选择在所有操作成功后自动合并 PR。

让 Agent Merge 在所有检查通过后合并 PR！

5. 授予合并权限前，检查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求代理合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进代理的进度并解决它报告的阻塞项。继续前确认 PR 状态为 **Merged**；仅启用合并权限或代理正在运行并不代表合并已完成。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续前请先解决这些阻塞项。

## 总结和后续步骤

你已自动化开发流程的多个环节，包括生成代码、测试和验证代码，以及管理拉取请求。你：

- 了解了 Agent Merge 以及它如何自动管理合并流程。
- 检查了完整的功能 PR 和验证证据。
- 完成检查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建分类画布][next-lesson]，探索与代理检查、规划和可视化工作的新方式。

## 资源

- [使用 GitHub Copilot app 管理问题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
