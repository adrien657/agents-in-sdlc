---
title: "练习 2 - GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云端代理可以自主执行更新代码和添加功能等任务。完成后，它会创建一个草稿 PR，供开发者检查。这能将繁琐任务交给代理处理，加快开发流程，让开发者专注于更重要的工作。

本课将使用 Copilot 云端代理了解：

- 如何自定义生成代码的环境。
- 如何确保操作安全。
- 明确界定问题范围的重要性。
- 如何将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些希望解决的技术债务。最初受雇开发网站的承包团队没有为代码编写文档。首先，他们希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。他们想在每款游戏的详情页显示相关游戏（同一类别中的其他游戏），让访客继续浏览。他们暂时不需要完善的实现，只需要一个可用于用户体验验收测试的版本。虽然这项工作目前是阻碍因素，但还有其他优先级更高的问题。

这类工作很容易被不断推迟，适合分配给 Copilot 云端代理。它可以异步处理任务，让开发者先专注于其他工作，之后再回来检查结果。

## 了解 GitHub Copilot 云端代理

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发者一样在后台执行任务。你可以通过多种方式启动任务，例如[将 GitHub 问题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求来跟踪进度、设置环境并开始处理任务。你可以在 Copilot 会话运行期间或完成后查看详情。解决方案准备好供你检查时，Copilot 会在拉取请求中提及你。

## 明确界定指令范围的重要性

GitHub Copilot 并非魔法工具，使用它并不能省去思考。看似简单的操作往往也有复杂之处，因此请务必[认真界定交给 Copilot 云端代理的任务范围][cloud-agent-best-practices]。可以把它视为 AI 结对程序员：分阶段工作、不断学习、尝试和调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义说明

之前的练习介绍了自定义说明以及它们如何指导 Copilot。如果你已完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的实际效果；否则，现在可以快速查看。分配任务给 Copilot 云端代理前，先只读查看存储库中已有的说明文件，以便稍后观察它们的影响。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其留意 TypeScript 惯例和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将说明应用范围限定为 `**/*.test.ts` 文件。

下一部分将把 `Code lacks documentation` 问题分配给云端代理。留意结果 PR 中的 TSDoc 文档注释、TypeScript 惯例和文件注释头；这些都来自上述说明文件。后续练习还会再次检查这些内容。

## 设置 Copilot 云端代理的开发环境

无论由谁编写代码，通常都需要准备特定环境并运行设置脚本，确保环境可用。将任务分配给 Copilot 时也一样，因为它会像软件工程师一样完成工作。

云端代理使用 [GitHub Actions][github-actions] 作为工作环境。你可以创建[专用设置工作流][setup-workflow]，并将其配置在 `.github/workflows/copilot-setup-steps.yml` 中，让它在代理开始工作前运行，以便安装所需的开发工具和依赖项。实验室已经预先配置了该工作流。它会为单体 Astro 应用安装 Node.js、项目依赖项、端到端测试所需的浏览器，以及完成迁移和数据填充的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤设置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

这与其他 GitHub 工作流文件类似，但有几个关键点：

- 它只包含名为 `copilot-setup-steps` 的一个作业。Copilot 开始处理 PR 前，GitHub Actions 会运行此作业。
- 其中的 `workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动运行工作流。这样可以先验证工作流成功运行，不必等待 Copilot 启动它。

## 添加文档

大多数项目都存在文档过时或缺失的问题。此类技术债务经常无人处理，会拖慢工作进度，并增加维护代码库或帮助新开发者上手的难度。Copilot 擅长生成文档，因此很适合把这项工作分配给 Copilot 云端代理。它会在后台生成所需文档，稍后的练习中再回来检查。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 创建空白问题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚生成的 PR，其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中显示待办列表。它需要先创建环境（运行前面介绍的工作流）、分析项目并确定最佳处理方案。

13. 查看待办列表和即将执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理问题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何处理问题，包括探索代码和理解项目状态、暂停思考并确定合适的计划，以及编写代码。

这通常需要几分钟。Copilot 云端代理的一个主要目标是异步执行任务，让我们有时间处理其他工作。接下来就利用这一点：再分配一个任务给云端代理，同时开始为应用编写新功能。

## 在游戏详情页添加相关游戏区域

如前所述，GitHub Copilot 云端代理的一大优点是可以拆分工作：你处理一组任务时，它可以处理另一组。为设计团队添加相关游戏区域可能不会花很长时间，但这段时间仍可用于其他工作。现在将任务分配给 Copilot 云端代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，问题中的第一条评论旁边会出现一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理问题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！云端代理的工作方式类似软件工程师，因此你不必持续监控，任务完成后再检查即可。现在可以开始创建并使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云端代理][copilot-agents]。你可以将问题分配给云端代理，让它异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课涉及的内容：

- 如何自定义生成代码的环境。
- 如何确保操作安全。
- 明确界定问题范围的重要性。
- 如何将问题分配给 Copilot。

云端代理正在后台工作，现在可以开始创建和使用自定义代理。[Copilot 云端代理也可以使用 MCP 服务器][cloud-agent-mcp]，并且能够读取前面课程中介绍的自定义说明。

## 资源

- [关于 Copilot 云端代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
