---
title: "练习 4 - 自定义 agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义 agent？

GitHub Copilot 中的[自定义 agent][custom-agents-concept]让你可以创建专用于开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义 agent，可以为 Copilot 提供聚焦的说明、最佳实践、编码模式和领域知识，使其更有效地完成特定类型的工作。团队可以将专业知识固化为可复用的 agent，例如确保符合 [WCAG][wcag] 要求的无障碍 agent、遵循安全编码实践的安全 agent，或保持测试模式一致的测试 agent。

自定义 agent 由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以在 `~/.copilot/agents` 中全局定义。每个文件都包含 YAML frontmatter，至少包含 `name` 和 `description`，后面跟着用于定义 agent 行为、专业知识和说明的 Markdown prompt。

### 自定义 agent 与 agent 技能

自定义 agent 与 [agent 技能][agent-skills-concept]在逻辑上有一些重叠。两者主要通过 Markdown 文件定义，也都会指导 AI 如何执行操作。最简单的区分方式是：**自定义 agent** 负责执行工作，而 **技能** 是工具。

自定义 agent 拥有自己的上下文窗口，能够在工作过程中编排技能（甚至其他 agent）。在本实验中，无障碍自定义 agent 会根据无障碍准则审查并更新网站；执行任务时，它可以调用 pull request 工作流技能，或运行和管理测试的技能。

> [!NOTE]
> 编写自定义 agent 没有唯一正确的方法。和 AI 的其他用法一样，需要不断测试和迭代，找到适合环境和场景的做法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能访问其众筹平台，不受视觉能力或偏好影响。近期用户反馈指出，由于文字和背景颜色的对比度不足，有些用户觉得当前深色主题难以阅读。为解决这个无障碍问题，设计团队要求添加可开关的高对比度模式。

无障碍功能至关重要，因此希望尽快实现。接下来会使用自定义 agent 生成此功能。

本练习将：

- 查看现有的无障碍自定义 agent。
- 在 Copilot Chat 中使用无障碍 agent 实现高对比度模式。

## 查看无障碍自定义 agent

项目已经为你创建了一个无障碍自定义 agent。先查看它的内容，了解它将如何引导 Copilot。

返回 codespace，然后为无障碍功能创建一个从 `main` 分出的新分支（这样可以将第 3 课的筛选功能 PR 保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义 agent 必须包含带有 `name` 和 `description` 的 frontmatter。

3. 继续浏览后续部分，查看其中强调的内容：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat 中使用自定义 agent

VS Code 会在 Copilot Chat 视图底部的 agent 下拉菜单中显示 `.github/agents` 中定义的所有自定义 agent。选择自定义 agent 后，聊天会话将使用该 agent 的说明和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始一个干净的对话。不同练习所用模式和模型可能不同；每个步骤会在相关处说明。

1. 在 Chat 视图的 agent 下拉菜单中选择 **Agent**（如果尚未选择）。

   ![Chat 视图中的 agent 选择器截图。](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部的 agent 下拉菜单（它会显示当前 agent，默认为 **default**）。
3. 从可用 agent 列表中选择 **Accessibility agent**。
4. 向无障碍 agent 发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 会开始工作——探索代码库、提出变更并编辑项目文件。每项编辑都会在聊天中显示文件路径和差异，供你审查。
6. 随着编辑逐步应用，**Files changed** 指示器会更新，以显示 agent 修改的文件。

> [!NOTE]
> 这个过程可能需要几分钟。Copilot 会实际修改存储库，包括更新 Astro 组件、CSS 和相关测试。

下一课将审查并引导这项正在进行的工作。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中的[自定义 agent][custom-agents]，也就是专用于特定任务和领域的 AI 助手。自定义 agent 可以将团队的专业知识和标准固化为可复用的 agent，帮助 Copilot 更有效地完成特定类型的工作。

本课介绍了以下概念：

- 如何定义自定义 agent。
- 如何在 Copilot Chat agent 模式中使用自定义 agent。

接下来，你将[监控并引导 agent 的工作][next-lesson]——审查实时变更，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义 agent][custom-agents]
- [在 IDE 中创建自定义 agent][creating-custom-agents-ide]
- [VS Code 中的自定义 agent][custom-agents-vscode]
- [自定义 agent 配置][custom-agents-config]
- [awesome-copilot 上的自定义 agent][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理 agent →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
