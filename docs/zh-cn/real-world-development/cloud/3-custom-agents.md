---
title: "练习 3 - 自定义 agent"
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

自定义 agent 可以用于：

- 了解如何定义自定义 agent。
- 将任务分配给自定义 agent。

## 场景

Tailspin Toys 致力于让所有用户都能访问其众筹平台，不受视觉能力或偏好影响。近期用户反馈指出，由于文字和背景颜色的对比度不足，有些用户觉得当前深色主题难以阅读。为解决这个无障碍问题，设计团队要求添加可开关的高对比度模式。

无障碍功能至关重要，因此希望尽快实现。接下来会使用自定义 agent 生成此功能。

## 查看无障碍自定义 agent

项目已经为你创建了一个无障碍自定义 agent。先查看它的内容，了解它将如何引导 Copilot。

返回 codespace，然后查看无障碍自定义 agent 文件：

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义 agent 必须包含带有 `name` 和 `description` 的 frontmatter。

3. 继续浏览后续部分，查看其中强调的内容：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见陷阱和错误列表。

## 创建并分配 issue

Mission control 是管理环境中所有 agent 的中心位置。你可以在那里向 Copilot cloud agent 分配任务、监控任务，甚至重定向 agent 并提供额外指导。现在先将添加高对比度模式的任务分配给 Copilot。

1. 前往存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新建 issue 对话框。
4. 选择 **Blank issue**，创建新 issue。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从自定义 agent 列表中选择 **Accessibility agent**。

    ![Copilot cloud agent 分配界面的截图，其中突出显示了自定义 agent 和无障碍 agent](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 就会在后台开始处理任务。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中的[自定义 agent][custom-agents]，也就是专用于特定任务和领域的 AI 助手。自定义 agent 可以将团队的专业知识和标准固化为可复用的 agent，帮助 Copilot 更有效地完成特定类型的工作。

本课介绍了以下概念：

- 如何定义自定义 agent。
- 如何将任务分配给自定义 agent。

Copilot 正在实现高对比度模式，接下来可以在 mission control 中[监控并指导 agent 会话][next-lesson]。

## 资源

- [关于自定义 agent][custom-agents]
- [为组织启用自定义 agent 的准备工作][org-custom-agents]
- [为企业启用自定义 agent 的准备工作][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot cloud agent][previous-lesson] | [下一课：监控和管理 agent →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
