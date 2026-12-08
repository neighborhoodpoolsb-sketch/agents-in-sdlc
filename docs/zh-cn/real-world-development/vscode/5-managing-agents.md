---
title: "练习 5 - 监控和管理 agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义 agent][previous-lesson] |
|:--|

使用 GitHub Copilot agent 模式时，它会自主探索代码库、提出变更、编辑文件并运行命令。由于这些工作在你的计算机上实时进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接在聊天中审查每个差异、接受或拒绝单项更改，并通过后续提示引导对话、完善或扩展工作，无需离开编辑器。

本练习将：

- 实时监控无障碍 agent 的工作。
- 审查并接受建议的文件编辑。
- 在会话进行期间引导 agent，除了高对比度模式外还添加浅色模式切换。

## 场景

[练习 4][previous-lesson]中使用的无障碍自定义 agent 正在实现高对比度模式。工作进行期间，设计团队提出了额外要求：他们也希望为觉得默认主题过暗的用户添加浅色模式切换。你不需要从头开始新对话，而是可以引导当前会话扩展工作内容。

## 监控 Copilot 的进度

Copilot Chat 视图会显示 agent 执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每次文件编辑都会在聊天中显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. agent 工作时，滚动聊天以查看每次工具调用。你会看到文件读取、文件编辑，以及它请求运行的终端命令。
3. agent 提出文件编辑时，差异会显示在聊天中：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让 agent 再尝试一次。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看 agent 在此会话中修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），agent 会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待 agent 完成高对比度模式。完成后，应该会看到总结变更的最终消息。

## 引导 agent 添加浅色模式

高对比度模式完成后，可以在同一对话中继续添加浅色模式切换。由于继续使用当前聊天会话，agent 会保留先前工作的上下文，包括修改的组件、采用的样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent 会接续先前的工作，探索已完成的变更，并提出浅色模式的新增内容。
3. 按照审查高对比度模式的方式，逐项检查新编辑。使用 **Keep** 或 **Undo** 处理每个差异。
4. 如果 agent 的方向不符合预期，例如它尝试以你不喜欢的方式重构切换 UI，可以选择聊天输入框旁的 **Stop** 按钮停止任务，然后发送澄清提示。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以通过后续提示要求调整（“简化 CSS——使用 CSS 变量，而不是重复选择器”）、纠正方向（“不要添加第三个切换项，将浅色模式集成到现有设置面板”）或扩展范围（“为两个切换项添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查 agent 修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看变更文件的完整列表。应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并查看差异。确认其中体现了自定义 agent 的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储。
4. 确认满意后，在 Source Control 面板中暂存并提交变更。下一课会发布这些变更。

## 总结和后续步骤

你使用 Copilot Chat agent 模式监控并引导正在进行的会话：逐项审查文件编辑、接受或拒绝更改，并发送后续提示来扩展工作，同时保留现有上下文。

本课介绍了以下概念：

- 实时监控 agent 工作。
- 接受或拒绝单项文件编辑。
- 使用后续提示引导正在进行的会话。

在[下一课][next-lesson]中，你将把无障碍功能作为 pull request 发布，并审查本实验中本地自定义 agent 生成的变更。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用 agent 模式][agent-mode]

---

| [← 上一课：自定义 agent][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
