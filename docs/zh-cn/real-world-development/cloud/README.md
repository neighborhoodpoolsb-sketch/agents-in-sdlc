---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 让 GitHub Copilot 在云端异步工作。你可以在 GitHub 上分配任务，由 cloud agent 在后台接手——探索存储库、进行更改并创建 pull request——同时你可以处理其他工作。

在这一系列练习中，你将添加 cloud agent 会遵循的自定义说明，然后分配 GitHub issue 并让它实现任务。你还将审查并使用自定义 agent 来引导其工作方式，在 agent 控制面板中监控并指导会话，最后审查它创建的 pull request 并迭代改进结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加 cloud agent 将遵循的自定义说明 |
| [2. Cloud Agent][ex2] | 异步 agent | 将 issue 分配给 Copilot cloud agent |
| [3. 自定义 agent][ex3] | 专用 agent | 审查并使用自定义 agent |
| [4. 管理 agent][ex4] | 监控 | 监控并指导 agent 会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 拥有 GitHub 帐户，且订阅有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为帐户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费计划？符合条件的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所需的 agent、MCP、代码审查和 Copilot CLI 功能，因此可完成所有工作流。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 除 Copilot Free 外，Copilot Student、Pro、Pro+、Business 和 Enterprise 均可使用 cloud agent。对于 Copilot Business 或 Enterprise，管理员必须为组织启用该功能。

> [!NOTE]
> 本工作流不涉及 MCP。若要探索如何将 MCP 服务器与 Copilot 搭配使用，请参阅 [CLI 工作流](../cli/)或 [VS Code 工作流](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
