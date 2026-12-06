---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并运行测试。开发人员需要找到所有相关文件、进行修改、运行测试、调试，再找出遗漏的文件并继续修改。Copilot 智能体模式可以帮助处理这些步骤。

Copilot 智能体模式可以在 IDE 中更自主地工作。它会先探索现有项目结构，进行必要更新，运行测试等任务，并自动修复发现的问题。接下来使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体虽然名称相似，但适用于不同的体验。智能体模式在 IDE 中执行任务，便于快速反馈和交互；云智能体则像团队成员一样异步工作，通过议题和拉取请求与您协作。

本练习将介绍如何：

- 让 Copilot 智能体模式探索项目、识别相关文件并协调修改。
- 使用 Copilot 智能体模式跨 UI 和数据层实现新功能。
- 在将代码合并到代码库前审查 Copilot 生成的更改和测试。

## 场景

游戏列表不断增加，用户需要按类别和发行商筛选。上一练习中已添加发行商辅助函数，现在使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

先查看网站当前功能。

该网站是一个以开发者为主题的桌游众筹平台，用户可以浏览游戏及其详情。网站是单体 Astro 应用，构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有独立的后端 API 或客户端 UI 框架。可重复使用的数据访问辅助函数放在 `src/lib/` 中；交互功能使用少量范围明确的 Astro `<script>` 和标准 DOM API 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单体 Astro 开发服务器。

1. 返回 Codespace。上一练习结束后应位于 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 更新 `main`，并为筛选功能创建新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下内容：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 关闭。

5. 在按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）的同时，选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接时，会自动转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 的私有隧道，网站服务器正在其中运行。

### 浏览网站

网站启动后，可以浏览现有功能：

- **主页**：显示桌游列表及其标题、图像和描述。
- **游戏详情页**：选择游戏后查看标题、描述、发行商和类别等详细信息。

## 使用 Copilot 查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新对话。模式和模型选择因练习而异；每个相关步骤都会说明。

项目网站已经可以运行，但还可以添加新功能。先查看从模板创建的项目中自动生成的待办议题。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。该智能体可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好任何特定模型。构建课程时使用了 Claude Sonnet 4.5，因此将它写入说明，希望建议结果相对一致。由于 LLM 具有概率性，收到的建议可能与课程示例不同，这是正常且预期的情况。

> [!NOTE]
> LLM 具有概率性，因此 Copilot 可能使用不同的 MCP 命令，但仍应能完成任务。

3. 发送以下提示，让 Copilot 查看议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许运行列出所有议题的命令。
5. 查看生成的议题列表。

Copilot 还会根据它认为对用户最有用的事项为列表排序。

## 查看指令文件

让智能体生成代码前，先查看用于提供上下文的指令文件。项目中的[用户界面 (UI) 指令][ui-instructions]介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的整体指南，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍访问原则。
   - 针对 Astro、Tailwind CSS 和 Drizzle 等文件类型的具体指令链接。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以重复使用内容、拆分复杂指南，并为 Copilot 提供示例和模板。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## 实现筛选功能

完成筛选至少需要对应用进行三项更改：

- 在数据层 (`src/lib/`) 添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面并添加筛选 UI。

合并前还需要运行并通过测试。Copilot 智能体模式可以完成这些工作。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui**，添加 UI 指令文件。

   ![选择 UI 指令文件的示例](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍然选择 **Agent**。
4. 确认当前模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会探索项目、修改文件并运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中编辑器可能会显示 **Keep** 和 **Undo** 按钮。工作完成后，每项更改都会提供 **Keep** 或 **Undo** 选项，无需在工作进行时立即选择。

7. 按 Copilot 提示选择 **Continue** 以运行测试。

   ![Copilot Chat 请求确认是否运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. Copilot 可能会暂停，测试也可能暂时失败。这没有关系！Copilot 会在生成代码和运行测试之间迭代，直到完成任务且未检测到错误。

   ![Copilot 智能体模式的完整 Chat 会话](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在潜在问题。

> [!CAUTION]
> 始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站，试用新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。本课中，您了解了如何：

- 使用智能体模式跨 UI 和数据层实现新功能。
- 让 Copilot 探索项目、识别相关文件并协调修改。
- 在将代码合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 加分探索练习 - 实现分页

随着游戏列表增长，网站将需要分页。运用本练习学到的技能，让 Copilot 更新网站并实现分页。提示中可以考虑：

- 遵循现有最佳实践，包括使用已有的指令文件。
- 考虑分页方式：允许用户选择每页大小，还是使用固定大小。
- 编写提示时提供所需指导，帮助 Copilot 按预期实现功能。
- 可能需要通过提供上下文和请求更改进行迭代。这是使用 Copilot 的正常流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
