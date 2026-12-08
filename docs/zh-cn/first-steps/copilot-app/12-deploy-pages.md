---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审查其 pull request，并验证 Space Quiz 是否已上线。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

使用 GitHub Pages 为 Space Quiz 创建一个公开访问地址。Copilot 可以准备工作流并指导部署，但仍需自行审查变更并确认网站已上线。

本课将：

- 让 Copilot 配置 GitHub Pages 部署。
- 在合并前审查工作流和 pull request。
- 跟进部署并验证已发布的网站。

## 场景

Space Quiz 已经存储在 GitHub 存储库中，但用户还没有方便的试用方式。使用 GitHub Pages 发布这个单文件网站，无需添加服务器或运行时依赖，即可通过公开 URL 访问。

## 让 Copilot 准备部署

> [!WARNING]
> 创建 pull request 可能会提交并推送代码。发送此提示前，请检查审批设置和目标存储库。如果选择 **Approve all**，不要期待系统再单独要求确认。

在 Copilot app 中打开 `space-quiz` 会话，然后发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和 pull request

1. 确认仅在存储库尚无 README 时才添加 README。
2. 审查 pull request 变更，包括工作流的构建和部署步骤、触发条件及权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的 pull request 部署。
4. 如需修正，请提出要求并审查更新后的差异。授权合并前，等待必需的 pull request 检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权 agent 合并已审查的 pull request、更改存储库 Pages 设置并发布网站。只有完成审查并确认存储库及 pull request 后，才发送此提示。审批设置可能允许这些操作不经再次确认就执行。

将 `<PR_NUMBER>` 替换为已审查的 pull request 编号，然后单独发送以下提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz pull request；成功运行的 GitHub Actions“Deploy website”工作流，其中包含“Build website”“Upload artifact”和“Deploy to Pages”步骤；以及已上线的 Space Quiz，网址为 yourname.github.io/space-quiz/。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟进 GitHub Actions 部署运行，直到成功。
2. 打开报告中的 URL，确认 Space Quiz 已加载。

如果 agent 无法启用 Pages 或合并 pull request，请按照它提供的具体说明操作。只有部署成功且网站可以访问，才能将任务视为完成。

## 总结和后续步骤

Space Quiz 现在已作为实时网站发布，并且已亲自验证部署，而不是仅依赖 agent 的报告。继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
