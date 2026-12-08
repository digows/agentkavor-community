---
id: settings
title: "Kavor 中的 Settings：分类、作用范围与数据保留"
description: 找到 Kavor 的每一项设置，了解它作用于 Workspace 还是整个 Kavor，并控制数据保留多长时间。
kind: guide
lastReviewedAt: 2026-12-06
canonicalUrl: https://agentkavor.com/zh/docs/settings
---

# Kavor 中的 Settings：分类、作用范围与数据保留

Settings 把 Kavor 的偏好设置集中在一个窗口中。左侧栏把作用于当前 Workspace 的设置与作用于整个 Kavor
的设置分开；**Storage & retention** 页面显示每类数据占用多少空间、保留多长时间。

## 打开 Settings

点击 Workspace 顶部栏中的 **Settings** 按钮。窗口覆盖在应用上方，可以用 **×**、**Esc** 或点击窗口外部
关闭。

首次打开时进入 **Details & roots**。之后会回到你上次使用的分类。

有更新就绪时，**System** 分类会显示一个青色圆点，顶部栏按钮仍保留更新指示。

## 哪些设置作用于 Workspace，哪些作用于整个 Kavor

左侧栏分为两组：

- **WORKSPACE**，下方紧接当前打开的 Workspace 名称。这里的设置只作用于该 Workspace。
- **KAVOR**。这里的设置作用于所有 Workspaces。

每个页面的副标题都会重申作用范围：Details & roots 显示“Applies to”加上 Workspace 名称，Kavor 组中的页面
显示“Applies to all Workspaces”。

当某项设置的作用范围与所在页面不同时，名称旁会显示 **This Workspace** 标记。目前只有
Appearance & performance 中的 **Workspace effects** 属于这种情况：该页面作用于整个 Kavor，但这些效果按
Workspace 保存。

## 分类

| 分类 | 组 | 包含内容 |
| --- | --- | --- |
| **Details & roots** | Workspace | **Workspace details**（显示在顶部栏和 Workspace 选择器中的名称，以及 Workspace 根文件夹）、**Documentation roots** 和 **Diagrams folder**。 |
| **Appearance & performance** | Kavor | **Performance profile**，用于在整个 Kavor 中限制可选效果；以及按 Workspace 保存的 **Workspace effects**。**Reduced** 以及渲染受限时的 **Auto** 还会在新的 Terminal 中保留 2,000 行历史，并且不在 Terminal 内显示图片。 |
| **Agents** | Kavor | 空闲 CodingAgents 的休眠。 |
| **Web Browser** | Kavor | **Browser data**，用于清除 Web Browsers 共享 profile 中的历史记录、缓存文件、cookies 和网站数据；**Site permissions**（已记住回答的列表，在此查看和撤销）；以及后台页面的休眠。 |
| **Storage & retention** | Kavor | 每类数据的保留上限和手动清理。参见 [Storage & retention](#storage-retention)。 |
| **Privacy** | Kavor | 系统通知中 agent 最后一条回复的预览，以及匿名使用情况和性能分析数据的发送。 |
| **System** | Kavor | **Background operation**、**Software update**（包括 **Include unstable releases**）和构建信息。 |

设置换了位置，行为并没有改变：每项设置仍按原来的方式保存和应用。

关于 roots 和 Diagrams 文件夹，请参见
[Specification](./specification.md#用-documentation-roots-组织-specifications-和-diagrams) 和
[Diagrams](./diagrams.md)。Provider 账户位于顶部栏的 **Accounts** 组中，不在 Settings 里；请参见
[CodingAgent Accounts](./coding-agent-accounts.md)。

## Storage & retention

Kavor 默认会限制保存的数据量。没有这种清理，旧消息、迁移备份和缓存会不断增长。新 profile 已默认启用
保留策略，你可以在此页面修改每一项上限。

### 每一行控制什么

| 行 | 默认值 | 选项 |
| --- | --- | --- |
| **Messages between CodingAgents**（连同每条消息的接收者） | 180 天 | 30、90、180 或 365 天，或 Forever |
| **Channel messages** | 180 天 | 30、90、180 或 365 天，或 Forever |
| **Migration backups** | 最近的 3 份 | Last 1、Last 3 或 Last 5 |
| **Web Browser cache**（共享 profile 的 HTTP 缓存和代码缓存） | 1 GB | 256 MB、512 MB、1 GB 或 2 GB |
| **Kavor Code Cache and GPU caches** | 合计 512 MB | 256 MB、512 MB 或 1 GB |
| **Terminal recovery and history of deleted Nodes** | 在下次清理时移除 | 无选项 |
| **Crash reports** | 30 天 | 7、30 或 90 天 |

各项上限的作用方式：

- **消息的时长从创建时起算。** CodingAgents 之间超过上限的消息会连同其接收者一起删除。
- **Channel messages** 包括 Channels 的处理记录和 Agent 的对话记录。移除一条消息时，发给 Agent 的请求、
  Agent 的回复和附件记录会一并移除。WhatsApp 附件在七天后过期的规则保持不变。
- **Migration backups** 是 Kavor 迁移数据库前创建的 `kavor.before-schema-v*` 副本。在上限内保留最新的几份。
  其他 `kavor.before-*` 文件，例如你手动制作的副本，永远不会被触碰。
- **超过上限的缓存会被整体清空**，因为无法只移除最旧的条目。
- **Kavor Code Cache 和 GPU 缓存**在 Kavor 运行期间保持打开。超过上限时，它们会在 Kavor 下次启动时被清空。
  它们的大小在这次重启之后才会下降，该行不显示清理释放的空间。
- **已删除 Terminal 的残留内容**，即恢复数据和历史记录，会在下次清理时移除。

Kavor 数据库内部释放的空间由数据库自身复用。因此，页面报告的是删除了哪些内容，而数据库文件的大小不会减小。

### 永不删除的内容

- 投递被保留、仍在队列中或尚未投递的消息；
- 尚未结束的 Channel 对话，例如待回答的问题；
- 在未完成投递的回复历史中，或在进行中的 provider 切换中被引用的消息，直到这些过程结束；
- Web Browser 的 cookies 和网站数据；
- 仍然存在的 Terminal 的恢复数据和历史记录；
- Kavor 正在从中恢复或迁移的备份。

页面底部汇总了这份清单。

### 旧消息已被移除时

较新的消息可能回复了一条已被保留策略删除的消息。较新的消息仍然保留；在回复历史中，旧消息的位置显示
**Earlier message removed by retention**。读取会话或消息仍然正常。

直接回复已移除的消息会失败，并返回消息已不存在的错误，不会发送任何内容。这同时适用于 CodingAgents
之间的消息和 Channel messages。

### 清理何时运行

首次清理在 Kavor 启动 10 分钟后运行，之后每 24 小时运行一次。清理在后台进行，不会卡住界面，也不会
延迟消息投递。

修改后的上限从下次清理起生效。在此之前，该行显示 **Applies at the next cleanup**。修改上限无需确认，
因为此时不会删除任何内容。

### 立即清理

1. 打开 **Settings → Storage & retention**。
2. 点击 **Clean up now**。

清理运行期间，按钮处于禁用状态并显示 **Cleaning up…**。完成后，页面顶部会显示类似
“Last cleanup: today 09:12 · freed 412 MB”的信息。表格中每一行的大小会更新，下方显示该行释放的空间，
例如“−120 MB last cleanup”。

首次清理之前，页面顶部显示 **No cleanup yet**。仍在测量的大小显示为“—”，无法读取的大小显示为
**Unavailable**。

### 如果清理失败

页面顶部显示 **Last cleanup failed** 及原因。数据保持原样：清理绝不会只删除一条消息及其接收者中的一部分。
某一行失败不会妨碍其他行的清理。

## 限制

- 保留策略不会删除 provider CLI 的原生对话记录，例如 Claude Code 或 Codex 的记录。
- 只有在 **Web Browser** 中使用 **Browser data** 时，cookies 和网站数据才会被清除。
- 清理后 Kavor 数据库文件不会缩小；空间在内部复用。
