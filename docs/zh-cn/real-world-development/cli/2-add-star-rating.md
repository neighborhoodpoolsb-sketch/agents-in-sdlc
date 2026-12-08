---
title: "第 2 课 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中检查变更，并将其作为第一个 pull request 合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试对话后，现在可以首次修改项目了。先从小处着手：游戏数据中已经有星级评分，但主页的游戏卡片尚未显示它。让 agent 显示评分、审查变更，然后将其作为第一个 pull request 合并。

本课将：

- 在功能分支中开始一次专注的 Copilot 对话。
- 让 agent 对项目进行小幅修改。
- 使用 `/diff` 审查变更。
- 在转发的浏览器中运行应用并确认变更。
- 创建并合并第一个 pull request。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，游戏详情页已经显示评分。但主页上的游戏卡片只显示标题、类别、发行商和说明。作为热身练习，让 agent 在每张卡片上显示现有评分。这项小而独立的修改很适合作为第一次会话。

## 对话的组成

**对话**是你使用 Copilot CLI 执行任务的地方。与 Copilot app 不同，普通 CLI 对话会使用终端当前检出的存储库和 Git 分支，而不是创建专用工作树。保存的对话允许你稍后返回同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

在对话中可以看到三类内容：你发送的提示和 agent 回复、agent 探索及编辑文件时的工具活动，以及可通过 `/diff` 检查的变更。

## 开始对话并请求修改

开始新的对话，实现此功能：

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot CLI 尚未启动，请运行：

   ```bash
   copilot --yolo
   ```

4. 输入斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保开始新会话。
5. 使用以下提示请求修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到显示游戏详情的文件并生成所需代码。现在已经使用 Copilot CLI 添加了新功能。

## 审查差异

所有 AI 生成的变更——即使很小——在合并前也都需要审查。现在直接在 Copilot CLI 中检查变更。

1. 输入 `/diff` 并检查每个已更改文件。
2. 确认游戏卡片在有评分时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种情况。
4. 查看 Copilot 运行的检查结果，并要求它修复任何失败。
5. 审查完成后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的结果具有概率性，而非确定性。代码可能有所不同。请审查其行为，不要期待某种完全一致的实现。

## 检查变更

不能只阅读代码并假设它可以运行。让 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的用户界面 (UI)。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示了满分为 5 分的评分。
4. 返回 Copilot 并让它停止所启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个 pull request

功能已完成！接下来创建 pull request (PR)，将新代码合并到项目中。

1. 让默认 agent 提交变更：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，打开 PR。
4. 审查已更改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace 并使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你使用 GitHub Copilot CLI 发布了第一个变更。具体来说，你：

- 在功能分支上开始了一次专注的 Copilot 对话。
- 让 agent 对游戏卡片进行小幅修改。
- 使用 `/diff` 审查变更。
- 运行应用并在转发的浏览器中确认星级评分。
- 创建并合并了第一个 pull request。

接下来，从筛选 issue 入手，使用 [Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
