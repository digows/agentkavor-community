---
id: terminal
title: "Kavor 中的 Terminal：让人和 agent 都看得见执行过程"
description: 在 Canvas 上使用真实 shell，通过规范路径连接上下文，并让 CodingAgent 在不失去监督的前提下协助工作。
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/zh/docs/terminal
---

# Kavor 中的 Terminal：让人和 agent 都看得见执行过程

Terminal 是 Canvas 上的真实 shell。你仍然输入命令、跟踪 logs、操作熟悉的工具；Kavor 则在该会话周围
增加上下文、可观察性和协作。

目标不是把执行藏在按钮后面，而是让人和 CodingAgent 在同一个可见环境中工作，并各自受到清晰边界约束。

![Terminals、Files、Specifications 和 CodingAgents 在 Canvas 中连接成工作图](https://media.agentkavor.com/editorial/nodes-and-connections/graph.b499a1b842e8.jpg)

## Terminal 拥有什么

每个 Terminal 都有自己的会话、shell，以及由 Node 保留的屏幕历史。当职责不同——例如应用、测试、
数据库、logs 或你已经打开的远程机器——多个 Terminals 很有用。

进程仍是 shell 进程。Kavor 不会把显示的文字等同于成功，不会把每条命令变成持久任务，也不会因为工具打印
乐观消息就假定它已经完成。

### Lighter Terminals

位于可见窗口区域之外且未获得焦点的 Terminal 或 CodingAgent 会停止绘制新输出，直到它重新进入视野。随后它会按顺序重放错过的内容。其进程从不会因此变慢，对获得焦点的 Node 的输入也从不受影响。

**Reduced** 性能配置，以及渲染受限时的 **Auto**，还会在你新建的 Terminal 中保留 2,000 行历史，并且不在 terminal 内显示图片。该配置在 **Settings → Appearance & performance** 中设置。

Terminal 在屏幕外时若出现超长输出爆发，有一个上限。超过约 1,000,000 个字符后，Terminal 会在重新进入视野时从 Kavor 的副本重新加载，停在底部，并清除所有选择。

## 它单独能做什么

即使没有 Connections，Terminal 仍能在 Workspace 内保持 shell，避免切换外部窗口打断工作流。你可以运行
交互命令、观察长期进程，并在同一 Canvas 上保留不同会话。

Connections 在不替换 shell 的情况下加入参与者和规范来源。

## 它从图中获得什么

Terminal 接受四种直接配对：

| Connection | 带来的能力 |
| --- | --- |
| **Terminal + CodingAgent** | Agent 可以执行相关命令、跟踪进程、读取屏幕或历史，并在授权时中断执行。可带有 `terminal_read_only`。 |
| **Terminal + File** | 通过你选择的环境变量导出 File 的规范绝对路径。 |
| **Terminal + Specification** | 通过环境变量导出 Specification Markdown 的规范绝对路径。 |
| **Terminal + Trigger** | 把活动会话选为 Schedule 定时命令的直接目标。 |

如果 CodingAgent 和 Terminal 已在同一可达组件中，就不必直接相连。不过，只有直接 Connection 可以使用
`terminal_read_only` 声明并强制该 agent 只观察。

## 协助，而不是争夺键盘

Terminal 是共享表面，人具有优先权。CodingAgent 不应把命令覆盖到你尚未输入完成的文字上。输入不安全时，
操作会等待或返回需要处理的条件，而不是破坏命令行。

对于 agent 发起的工作，Kavor 会关联命令与观察。Agent 可以等待结果、取消对应执行或查询可见状态。对于
已有会话，它会选择合适视图：当前屏幕、有限 tail 或完整 buffer。

区别很重要。屏幕回答“人现在看到了什么？”，tail 适合近期 logs，完整 buffer 则服务于真正需要历史的调查，
而不会把每次交互变成自动上下文 dump。

## 使用 Files 和 Specifications，而无需复制路径

File 或 Specification 的 Connection 会接收一个环境变量名。它的值始终是源的规范绝对路径，而不是内容。

```sh
node "$IMPORT_SCRIPT" --input "$SOURCE_FILE"
```

```sh
markdownlint "$SPECIFICATION_FILE"
```

变量在 Terminal 会话启动时应用。如果 shell 打开后 Connection 或参数发生变化，新配置会等待该会话重启。
`TERM` 和 `COLORTERM` 由模拟器保留。

使用表达职责的名称，例如 `CHECK_SQL`、`SPECIFICATION_FILE` 或 `IMPORT_SCRIPT`。图变大后，`FILE` 这样的
通用变量会失去含义。

## 把文件和图像粘贴到会话输入中

使用文件或截图时，不必手动输入路径。在 Terminal 或 CodingAgent 的 terminal 界面中粘贴，
插入的是为会话准备的文件引用，不是命令行中的二进制内容。

1. 从操作系统文件管理器复制文件，或将 PNG/JPEG 图像复制到剪贴板。
2. 将焦点放在已打开的 Terminal 或 CodingAgent 会话输入中。
3. 使用上下文菜单的 `Paste`，或该界面的粘贴快捷键。
4. 检查插入的路径，补全命令或请求后再发送。

例如，将出错表单的截图粘贴到 CodingAgent 输入中，然后请求：

先将截图引用粘贴到 CodingAgent 输入框，再发送此请求。复现问题所需的 WebBrowser 也必须可达。

```prompt
用引用的图像比较表单与其实现。在已连接的 WebBrowser 中复现问题，并在修改代码前描述观察到的差异。
```

**预期结果:** agent 先说明观察到的差异，再提出变更。图像解读取决于 harness；粘贴引用不能证明已读取图像。

Kavor 提供引用；是否能理解图像取决于 provider。粘贴图像不等于在 Terminal 中 inline 显示图像，
也不能证明 harness 已经分析了它。

如果剪贴板里是图像本身，Kavor 在应用本地配置目录中保存副本，并插入文件路径。超过 20 MB 的图像不被接受。
如果是现有文件引用，就使用这些路径。没有文件或图像时，文本仍按文本粘贴。

这个操作不会在 Canvas 中创建 File 或 Connection，也不会提供环境变量。要让资源长期明确地参与图，
使用 [File](./file.md)；要通过 Connection 向 shell 提供路径，使用上一节的步骤。
发送到 provider 前，请检查敏感内容。

Terminal、编辑器和页面内的快捷键属于该界面。要复制或移动 **Nodes**，先把焦点放到 Canvas，
再按[图的操作步骤](./nodes.md#复用图而不必重建每个-node)执行。

## 三种实用模式

### 带可见证据的实现

连接 Specification、CodingAgent 与 Terminal。Agent 只执行相关检查，保留必要 output，并把结果记录为
output。你观察同一个 shell，随时可以介入。

### 诊断运行中的应用

把应用保留在一个 Terminal，把测试或查询放在另一个。可达的 CodingAgent 查看必要屏幕或 tail，形成假设，
再执行有边界的命令。Logs 对你保持可见，调查不会变成黑箱。

### 受监督的远程操作

你在 Terminal 中打开 SSH 会话。CodingAgent 在授权时帮助解释状态、建议或执行命令。Kavor 不会变成远程
服务：凭据、连接、shell 和监督仍留在你打开的会话中。

## 一个实用图

```text
Specification — Maintainer — Reviewer
                     │
                  Terminal
                     │
              File: check.sql
```

Maintainer 把 Specification 作为契约，把 File 作为明确来源，并用 Terminal 执行检查。Reviewer 评估结果和
证据。File + Terminal Connection 提供 `CHECK_SQL`，shell 无需手动复制路径即可使用。

## 更好的起始请求

让显示故障的 Terminal 可达，并在 Specification 中标明已授权的范围。不要用其他会话代替真正需要调查的会话。

```prompt
只使用可达上下文诊断故障。先读取 Terminal 当前屏幕。一次执行一条命令，说明它能区分什么，并保留
Reviewer 需要的 output。不要中断我启动的进程；在任何破坏性操作或扩大 Specification 范围前停止。
```

**预期结果:** 诊断把命令与观察结果对应起来，不中断你的进程。受限的操作必须说明，不能绕过。

用于监控：

用来跟踪可达 Terminal 中的日志。说明需要观察的事件，以及监控何时结束。

```prompt
只跟踪此 Terminal 必要的 tail。出现新证据时通知我；不要把没有新行视为成功，也不要在调查结束后留下
仅为调查启动的 watcher。
```

**预期结果:** agent 报告新信号，并只结束自己启动的监控。没有新行不代表成功。

## 示例：无需重启一切即可调查失败

Web 应用在 Terminal App 中运行，但表单无法完成提交。保持这个进程运行，使用另一个 Terminal——Checks——执行检查。
将 CodingAgent 连接到所需资源，并请求：

在同一图谱中准备 Terminals App、Checks 和 WebBrowser。如果 Nodes 使用其他名称，请替换。

```prompt
观察 Terminal App 的当前屏幕，在连接的 WebBrowser 中复现错误。将操作时间与日志对应起来。不要重启服务器，
也不要中断我的进程。如果需要单独执行命令，请使用 Terminal Checks，并记录每项检查确认或排除了什么。
```

**预期结果:** 报告将复现过程与日志对应，区分已证实的原因和假设，并保留你启动的服务器。

如果是 Node.js 项目，Terminal Checks 中的一项简单检查可以确认环境：

```sh
node --version
```

调查应用时，智能体应先查看项目脚本和约定，再选择项目实际使用的命令。从其他技术栈复制的通用命令不能证明这次失败的原因。

预期结果是把操作、观察到的输出与已证实的原因或边界明确的假设联系起来。例如，“请求到达了服务器，但返回校验错误”
比“服务器似乎有问题”更有用。完成授权的修复后，重复相同路径，以比较结果。

### 跟踪你启动的进程

你也可以启动 build，然后让 CodingAgent 只跟踪相关输出：

在 Terminal 中启动 build，并使其可达。将请求粘贴给只应跟踪输出、不应在该会话输入命令的 CodingAgent。

```prompt
跟踪这个 Terminal 中的 build。使用近期输出，仅在必要时查看更多历史。报告你能观察到的结果，以及支持结论的消息。
进程运行期间，不要发送命令，也不要结束进程。
```

**预期结果:** agent 报告观察到的结果及其证据，让进程和输入继续由人控制。

请求用于协调协作；`terminal_read_only` Guardrail 可以将 Kavor 操作限制为观察。你继续使用 shell，智能体则帮助解释可见状态。

## 只读 Guardrail

`terminal_read_only` 保留检查能力，并阻止通过该直接 Connection 修改会话、进程或输入。它适合需要读取证据
但不应执行修复的 Reviewer。

Guardrail 属于这一对。它不会让整个 Terminal 全局只读，也不会替代操作系统权限。

## 重要限制

如果 OSC 8 超链接刚输出到指针已经停留的行，可能不会立即激活。打开前先把指针移到另一行，再移回来。此悬停限制不表示生成链接的命令失败。

- Terminal output 不会自动证明外部效果正确发生。
- CodingAgent 不应干扰尚未完成的人类输入。
- 破坏性命令仍需准确范围和适当授权。
- Connection 提供的变量包含路径，不是内容或 secret。
- 这些变量改变后，必须重启 Terminal 会话才能进入环境。
- Schedule 只向打开的会话交付。启动时，如果 Terminal 被标记为保持打开且是运行中 Trigger 的目标，Kavor 可以
  恢复它，但不会自动恢复应用关闭期间错过的命令。
- 仅为调查启动的进程，在不需要继续为人保留时应停止。
- 多个 Terminals 只有在代表真实职责时才有帮助；无目的复制只会分散运行状态。

## 委派命令前

请确认：

- 这是承担该职责的正确 Terminal 吗？
- 是否有人正在输入？
- 命令是否有边界，并在必要时可逆？
- Agent 是否知道什么 output 构成证据？
- 需要屏幕、tail 还是完整历史？
- Files 与 Specifications 是否使用易懂的变量名？
- Reviewer 是否应在 `terminal_read_only` 下观察？
- 何时停止、等待或询问你的决定是否清楚？

当执行保持真实、上下文明确、监督没有消失时，Terminal 才会在图中产生价值。

查阅 [Connections 矩阵](./connections.md)，了解
[CodingAgents 如何查看和构建 Canvas](./coding-agents-and-canvas.md)，或配置
[Schedule 的命令与 prompts](./schedule.md)。
