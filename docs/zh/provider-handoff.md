---
id: provider-handoff
title: "切换 provider，继续当前工作"
description: "在同一个 CodingAgent 上切换 provider，确认任务上下文是否接续，并设置自动 Handoff。"
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/zh/docs/provider-handoff
---

# 切换 provider，继续当前工作

一项任务已经开始，你想换一个 AI 编程工具接着做。使用 **Handoff**，Kavor 可以在同一个 CodingAgent 上切换工具，并保留该 Node 在 Canvas 上的位置和 Connections。

**provider** 是运行 CodingAgent 的 AI 工具。以下流程适用于 Kavor 支持的 provider。本例从 Claude Code 切换到 Codex，另有一个 CodingAgent 负责审查。

## 开始前

- 在同一台电脑上安装切换前后要用的 provider，并分别登录。要跟着示例操作，请准备好 Claude Code 和 Codex。可在顶部栏的账户面板中查看访问情况。
- 打开有练习项目的 Workspace。在同一个 Canvas 上，准备一个使用原 provider、负责实现的 CodingAgent。想练习搭档分工时，再添加一个具有 **Code Reviewer** Role 的 CodingAgent。**Role** 定义 CodingAgent 的职责和指令。
- 点击 **Relaunch** 启动负责实现的 CodingAgent。先用原 provider 完成至少一轮交互，给目标 provider 留下一段可查阅的对话。

### 复制这段提示词

将它粘贴到使用 Claude Code 的 CodingAgent 中。请使用可以新建或修改 `README.md` 的练习 Workspace。

```prompt
请在 README.md 中添加“如何运行测试”一节，不要修改其他文件。这一轮只查看项目并告诉我找到的测试命令。如果没找到，请说明。等我确认后再开始编辑。
```

**预期结果。** Claude Code 会告诉你找到的测试命令，或说明未找到。此时文件保持原样。之后可以借助这条答复和“只修改 README”的要求，检查工作是否顺利接续。

## 手动切换 provider

如果已经选好接下来要用的工具，就从 provider 所在的一行打开切换菜单。

1. 在正在使用的 CodingAgent 上，点击名称正下方的 provider 一行。该控件名为 **Continue with another provider**。
2. 选择目标 provider，例如 **Codex**。阅读切换说明，并在出现 **Model**、**Permission**、**Account** 时核对相应信息。如果它出现在 **Needs setup** 中，根据提示完成安装或登录。
3. 点击以 **Switch to** 开头、后接目标名称的按钮，例如 **Switch to Codex**。如果当前轮次还在进行，Kavor 会等它结束。如果 CodingAgent 正空闲，切换会立即开始。
4. 确认同一个 Node 已显示目标 provider，并且原有 Connections 仍在。首次切换到目标 provider 时，它会开启自己的会话，并可以读取原 provider 保存的内容。原生会话仍保留在原 provider 中。如果目标启动失败，请查看 Node 上的消息，并确认哪个 provider 仍在使用。

![同一个 CodingAgent 的顶部栏显示 Codex，原 Connection 仍可见，答复中提到了 README 的改动限制。](https://media.agentkavor.com/releases/3.0.0/guides/switch-coding-agent-provider/poster.54ce5f268e13.png)

*在这个例子中，同一个 CodingAgent 从 Claude Code 切换到 Codex，并找回切换前记录的限制。*

[观看如何切换 provider 并检查上下文](https://agentkavor.com/zh/videos/switch-coding-agent-provider)

## 确认新会话已读到上下文

顶部栏显示新工具，说明切换已经完成。想确认任务上下文是否也接续上了，可以在同一个 CodingAgent 中先请它总结，再决定是否继续操作。跟着本例操作时，请等 Codex 会话准备好，再粘贴下面的内容。

```prompt
在编辑之前，请总结上一段对话中约定的限制，以及下一步要做什么。请等我确认。
```

**预期结果。** Codex 会说出改动仅限于 `README.md`，并说明还有哪些工作要做。如果答复没有提到这条限制，请重新说明，再允许它编辑。如果手动切回这个 CodingAgent 此前使用过的 provider，Kavor 会恢复该 provider 的旧会话，并让它访问上次离开之后发生的内容。

## Kavor 何时会自动切换

如果某个 provider 的额度耗尽，Kavor 可以在本轮结束后寻找其他选择。账户轮换会优先尝试，用的是**同一个 provider** 下的其他账户。自动 Handoff 则会切换到**另一个 provider**，前提是 Kavor 确认当前 provider 下符合条件的账户都没有剩余额度。如果使用固定账户、根据用量无法确认剩余额度，或仍有额度可用，CodingAgent 可能会继续使用当前 provider。

1. 在 provider 一行的菜单中，检查该 CodingAgent 的 **Automatic provider handoff**。
2. 要使用 **Workspace providers**，请从顶部栏打开相应 provider 的账户面板，为原 provider 和至少一个目标 provider 打开 **Provider Auto Handoff**。这些开关默认关闭。要为这个 CodingAgent 单独指定列表，请点击 **Change in Settings**，打开 **Collaboration**，选择 **This CodingAgent's list**，再勾选原 provider 和允许切换到的目标。
3. 目标 provider 必须已安装、已登录，并有可用额度。如果分配了 Role，只有这个 CodingAgent 从未使用过该 provider，并且 Kavor 能为相应账户确认一组模型和推理级别设置，才会自动切换过去。如果 Kavor 确认这组设置不可用，可能会请你选择替代设置。

要确认自动切换是否完成，请查看同一个 Node 是否已显示另一个 provider。如果没有符合条件的目标，就会继续使用当前 provider。

![Collaboration 设置中已打开 Automatic provider handoff，并显示 Workspace providers 和 This CodingAgent's list 两个选项。](https://media.agentkavor.com/releases/3.0.0/guides/automatic-handoff-settings/image.855559f043a9.png)

*在 Collaboration 中，选择允许自动切换的 provider 列表。*

[了解同一 provider 下的账户与轮换机制](./coding-agent-accounts.md)。
[了解 CodingAgent 的控件](./coding-agent.md)。
