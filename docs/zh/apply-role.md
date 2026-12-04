---
id: apply-role
title: "为 CodingAgent 分配 Role"
description: "为 CodingAgent 分配 Role，并检查它收到的指令以及实际使用的模型设置。"
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/zh/docs/apply-role
---

# 为 CodingAgent 分配 Role

一个 CodingAgent 负责实现，另一个负责审查。如果每次对话都要重新说明分工，就会多出不少工作。在 Kavor 中，你可以为两个 CodingAgent 分别分配 **Role**，并直接在 Canvas 上检查分配结果。

**Role** 定义 CodingAgent 的职责，包括指令、模型和推理级别偏好，以及用来辨识该角色的外观。**provider** 是运行 CodingAgent 的 AI 工具，例如 Claude Code 或 Codex。

本例中，一个 CodingAgent 负责完成小改动，另一个负责审查。先为第一个分配 **Full-Stack Engineer**，有第二个时再按同样的步骤为它分配 **Code Reviewer**。

## 开始前

登录 Kavor，打开一个在 **Canvas** 上至少有一个 CodingAgent 的 Workspace。Canvas 是摆放 Nodes 和 Connections 的区域。需要新建时，从工具栏添加 CodingAgent，然后选择 **Claude Code**。要测试会话，请先安装对应的 provider 并登录。配置处于停止状态的 CodingAgent 时，可以保持会话关闭。

## 分配负责实现的 Role

如果 CodingAgent 还在使用默认指令，可以在开始工作前通过 Node 上的选择器分配 Role。

1. 在负责实现的 CodingAgent 的顶部栏中，打开 **ROLE** 标签页。如果它已有 Role，点击 **Change Role** 展开列表。
2. 搜索 **Full-Stack Engineer** 并选择该结果。首次分配时，面板会显示 **Assign Full-Stack Engineer?**。更换已有 Role 时，面板会显示新旧两个名称。
3. 查看确认后的影响，然后点击 **Confirm**。如果 CodingAgent 处于停止状态，Kavor 会保存 Role，供下次启动时使用，进程仍保持停止。

[![CodingAgent 旁打开了 ROLE 标签页，显示 Assign Full-Stack Engineer? 和 Confirm 按钮。](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/detail.7c7d937b264b.png)](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/full.848640761304.png)

*ROLE 面板显示即将分配的 Role，以及点击确认后会发生什么。*

如果 CodingAgent 正在运行，确认后进程会立即重启，并中断尚未结束的轮次。想让它完成当前任务，请等本轮结束后再确认。Kavor 会根据 provider 和会话的情况恢复原会话，或开启一个能够读取上一段对话的新会话。例如，如果已安装的 Claude Code 支持在恢复会话时应用新 Role，对话就会在同一会话中继续。确认前请查看面板上的说明。如果 Kavor 阻止更换 Role，请先查看原因再重试。

## 查看指令和正在使用的模型

确认后，可以在 **ROLE** 面板中核对分配结果。

- 重新打开 **ROLE**，查看 **Full-Stack Engineer**、Role 图标和 **Prompt** 中的指令。Node 会采用该 Role 的外观。你为 CodingAgent 取的名字仍会显示。
- 在 **Role defaults** 中查看该 Role 针对各个 provider 的偏好，再到 **This CodingAgent** 查看 **Requested**。如果有 **Running** 一栏，它会显示进程实际使用的设置。为这个 CodingAgent 单独设置过偏好，或 provider 拒绝了所请求的设置时，可以对照这两栏。
- 如果有第二个 CodingAgent，为它分配 **Code Reviewer**。现在 Canvas 上可以看出谁负责实现、谁负责审查。两者各自保留自己的进程和会话。

[了解如何在 Canvas 上划分职责](./agents-and-roles.md)。
