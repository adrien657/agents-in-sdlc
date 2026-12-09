---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云端代理处理了三项任务，以改善用户体验并添加功能。云端代理可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云端代理的任务，其中包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心，你可以查看所有拥有未关闭 PR 的代理任务、查看它们执行的操作，也可以为正在运行的会话提供指导。

本课将介绍如何：

- 使用代理页面监控云端代理任务。
- 在会话进行中引导代理添加功能。

## 场景

将任务分配给代理来创建高对比度模式后，团队意识到也可以顺便添加浅色模式。由于目前正要更新网站样式并添加模式切换功能，因此这是合乎逻辑的扩展。你将引导代理，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云端代理任务

查看当前分配给 Copilot 云端代理的所有任务的状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。列表中应包括分配给 Copilot 的以下任务：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，检查 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 工作进度和采用的方案而异。

4. 同时留意右侧显示的 PR 面板。你可以在这里查看 PR 和更改的文件，以便进一步监控。

## 引导云端代理

现在你已查看正在进行的任务，可以让 Copilot 在实现高对比度模式时也添加浅色模式切换。

1. 选择与添加高对比度模式有关的会话。确切标题可能因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时你会看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中突出显示引导活动会话对话框的云端代理任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 完成任务

与之前一样，Copilot 会继续处理更新后的任务！完成收到消息时正在执行的步骤后，它会将新请求纳入工作流程。

这通常需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，它是监控和引导 GitHub Copilot 云端代理任务的中心位置。在此任务控制中心，你可以跟踪所有活动和已完成的任务、检查正在执行的工作，也可以重定向正在运行的任务以调整范围或提供额外指导。

本课涉及的内容：

- 使用任务控制中心和代理页面监控云端代理任务。
- 重定向正在运行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来检查[Copilot 创建的拉取请求并继续迭代][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
