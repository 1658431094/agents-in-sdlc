---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

使用 GitHub Copilot 智能体模式时，Copilot 会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作会实时发生在您的计算机上，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。您可以查看每项内联差异、接受或拒绝单项更改，也可以使用后续提示引导对话、改进或扩展工作，而无需离开编辑器。

本练习将带您：

- 实时监控无障碍访问智能体的工作。
- 审查并接受建议的文件编辑。
- 在会话进行中引导智能体，除高对比度模式外再添加浅色模式切换。

## 场景

[练习 4][previous-lesson]中的无障碍访问自定义智能体正在实现高对比度模式。工作进行时，设计团队提出了新要求：为觉得默认主题太暗的用户添加浅色模式切换。您将引导现有会话扩展工作，而不是从头开始新对话。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每一步，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内联差异形式显示，并提供 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容查看工具调用。您会看到读取文件、编辑文件以及请求运行的终端命令。
3. 智能体提出文件编辑时，差异会以内联方式显示：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以选择聊天顶部的 **Files changed** 指示器，查看该会话中智能体修改的所有文件。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准您认可的命令。

5. 等待智能体完成高对比度模式。最后会显示一条消息，总结所做的更改。

## 引导智能体添加浅色模式

高对比度模式就绪后，在同一对话中继续添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留先前工作的上下文，包括修改的组件、采用的样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会从先前工作继续，查看已有更改并提出浅色模式更新。
3. 新编辑出现时，像处理高对比度模式一样逐项审查，并使用 **Keep** 或 **Undo**。
4. 如果智能体采取了不符合预期的方向（例如尝试以不喜欢的方式重构切换 UI），可以选择聊天输入框旁的 **Stop** 按钮停止，然后发送澄清提示。

> [!TIP]
> 引导进行中的会话比从头开始更快。可以用后续提示要求调整（“简化 CSS，改用 CSS 变量，避免重复选择器”）、纠正方向（“不要添加第三个切换开关，将浅色模式整合到现有设置面板”）或扩展范围（“为两个切换开关添加键盘快捷键”）。

## 审查工作集

提交前快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查所有已更改文件。应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并查看差异。确认代码遵循自定义智能体提出的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

您已使用 Copilot Chat 智能体模式监控并引导进行中的会话：逐项审查文件编辑、接受或拒绝更改，并通过后续提示扩展工作而不丢失上下文。

本课探讨了以下内容：

- 实时监控智能体工作。
- 接受或拒绝单项文件编辑。
- 使用后续提示引导进行中的会话。

在[下一课][next-lesson]中，您将把无障碍功能发布为拉取请求，并审查本地自定义智能体在整个实验中的成果。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
