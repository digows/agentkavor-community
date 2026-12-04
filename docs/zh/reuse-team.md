---
id: reuse-team
title: "添加 Team，并保存自己的团队"
description: "在 Canvas 上添加 Team，再把选中的 Nodes 和 Connections 保存起来，留待复用。"
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/zh/docs/reuse-team
---

# 添加 Team，并保存自己的团队

如果不同项目都需要同样的实现和审查分工，可以复用团队结构，省去逐个创建和连接的步骤。在 Kavor 中，你可以从目录添加 **Team**，也可以保存自己选中的内容，留待以后使用。

**Team** 是一组可复用的 **Nodes** 和 **Connections**。Node 是 Canvas 上的元素，例如 CodingAgent 或 Sticky Note。Connection 用来连接这些元素。Team 可以包含已经分配 **Role** 的 CodingAgent。Role 定义它负责的工作。

我们会从一个同时包含实现和审查人员的模板开始，再保存范围更小的选区，以便在另一个 Workspace 中使用。

## 开始前

登录 Kavor，打开一个用于练习的 Workspace，并在 Canvas 上留出空间。保存到个人库时需要联网。只有在启动某个 CodingAgent 时，才需要安装它使用的 provider（例如 Claude Code 或 Codex）并登录。

## 从模板组建团队

先打开模板详情，确认各自的 Role，再把模板添加到 Canvas。

1. 打开 **Roles & Teams**，切换到 **Teams** 标签页。
2. 打开 **Build & Review Team**。如果目录中没有这个模板，可以选择其他模板，并在详情中查看它包含哪些 CodingAgent。要照着本例创建这对搭档，请找包含 **Full-Stack Engineer** 和 **Code Reviewer** 两个 Role 的模板。
3. 在详情中点击 **Add to Canvas**。Kavor 会一并添加 Nodes 和 Connections，并在 Canvas 上选中它们。CodingAgent 会带着模板预设的 Role 加入，并保持**停止**。要使用其中一个，请按提示选择对应的 provider，然后在该 Node 上点击 **Relaunch**。

![Add to Canvas 添加团队和相应的 Connections，CodingAgent 仍处于停止状态。](https://media.agentkavor.com/releases/3.0.0/guides/add-team/animation.b387736b3200.gif)

*Add to Canvas 会把团队结构放到 Canvas 上。何时启动每个 CodingAgent，由你决定。*

## 保存自己的团队

如果只想复用这对搭档，或者已经为项目调整过结构，可以只把以后还会用到的 Nodes 保存起来。

1. 在 Canvas 的空白处拖动指针，框选这两个 Nodes。想一起保存记录工作目标的 Sticky Note，也可以将它纳入选区。要保留某条 Connection，请选中它两端的 Nodes。
2. 右键点击 Canvas 上选中的区域，选择 **Create Team from selection…**。
3. 在 **Name** 中输入 `实现与审查`，在 **Category** 中输入 `工程`。核对预览、**Nodes** 和 **Connections** 列表，以及哪些内容未纳入。如果核对时改动了选区，请在出现 **Refresh review** 时点击它。
4. 点击 **Create Team**。在 **Roles & Teams → Teams → Yours** 中找到 **实现与审查**。切换到另一个 Workspace，打开该 Team 并点击 **Add to Canvas**，确认同一结构可以再次使用。

![已保存的 Team 在 Yours 中打开，新 Workspace 显示了同一组 Nodes。](https://media.agentkavor.com/releases/3.0.0/guides/save-reuse-team/poster.3d3685a8aee2.png)

*将 Canvas 中选中的团队保存到 Yours，之后即可添加到另一个 Workspace。*

[观看如何保存并复用 Team](https://agentkavor.com/zh/videos/save-reuse-team)

Team 会保存你核对过的结构，包括 Roles、选中 Connections 上的 Guardrails，以及选中 Sticky Notes 的完整文本。会话、凭据和对话不会随 Team 保存。把 Sticky Note 保存到与账户关联的个人库之前，请先检查其中的文字。每次添加都会在 Canvas 上创建一组独立的团队成员和连接。

[了解如何为 CodingAgent 分配职责](./agents-and-roles.md)。
