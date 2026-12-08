---
id: web-browser
title: "WebBrowser：在 agent 面前开发和测试"
description: 使用 Kavor 共享的 WebBrowser 开发 Web 应用、复现 bug、调试页面并验证 E2E 流程。
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/zh/docs/web-browser
---

# WebBrowser 让应用同时出现在你和 agent 面前

WebBrowser 是 Canvas 中的实时 Chromium 表面。连接的 CodingAgent 可以观察、交互、等待、调试并测试你正在
查看的页面。

![CodingAgent 连接到 WebBrowser，让人和智能体看到同一个页面](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

阅读本指南时，可以在另一个标签页打开 [Kavor 的 WebBrowser 演示](https://agentkavor.com/zh/videos/web-browser-node)。

## 把 browser 当作开发工具

开发 Web 应用不只是修改文件。CodingAgent 还需要打开应用、与它交互、等待真实状态，并调查 browser 中发生
了什么。

通过 CodingAgent + WebBrowser Connection，agent 可以使用由 Kavor 中介的一组操作：

- **观察：** 读取页面状态、获取可访问性 snapshot、截取 screenshot；
- **交互：** 点击、填写字段、插入文本、按键、选择选项、勾选控件、滚动、拖动、上传文件和响应对话框；
- **同步：** 等待 selector、文本、URL、加载状态、网络空闲或特定条件；
- **调试：** 查看 console 消息、网络请求和保留的响应正文；
- **测试：** 复现 bug、运行 E2E 流程并保留视觉证据；
- **隔离场景：** 在受控测试中阻止、继续或模拟网络响应；
- **管理页面：** 打开、选择和关闭标签页，跟踪下载并处理身份验证挑战。

目标不是把 browser 隐藏在自动化之后，而是让 agent 工作时的状态和动作可验证。

## Web 应用的实用 loop

先让 WebBrowser 和 CodingAgent 位于同一组件。如果应用在本地运行，也连接启动服务器的 Terminal。

要求 agent 先观察页面再行动，复现失败路径，收集 console、网络或 screenshot 证据，在明确范围内修改代码，
然后等待新状态并重新验证完整流程。把结果和剩余风险记录到 [Sticky Note](./sticky-note.md)。

可以从这样的提示开始：

在可达的 WebBrowser 中打开应用。提供 URL 和预期行为；先在 Specification 中界定实施范围。

```prompt
打开连接的应用。先观察页面并在不修改代码的情况下复现流程。然后说明可能原因，提出最小修改，并用视觉和 console 证据验证完整路径。
```

**预期结果:** agent 从复现和证据开始，而不是预设变更。缺少认证或需要人工介入时，必须说明。

## 三个以证据为基础的开发示例

### 复现表单 bug

服务器在 Terminal 中运行、应用在 WebBrowser 中打开后，请求：

在你控制的应用中使用测试数据，并准备好服务器和 WebBrowser。修改代码需另行授权。

```prompt
先使用无效邮箱地址提交，再使用有效地址提交。编辑代码前，记录字段状态、显示的提示，以及是否发起了请求。
完成授权的修复后，重复这两条路径，并测试不刷新页面就修正地址的流程。
```

**预期结果:** 评审依据可见状态和观察到的网络行为，比较无效、有效和恢复路径，而不只看成功提示。

预期结果同时包含可见行为和观察到的请求。只有提示消息的 screenshot，不能证明提交被阻止；网络信息有助于验证这条标准。

### 查明页面为何变空

在可达的 WebBrowser 中保持故障页面打开。将请求粘贴到 CodingAgent；这次诊断不授权修改代码。

```prompt
观察页面，查看 console 错误，找出与缺失内容相关的请求。区分网络失败、非预期响应和渲染错误。
记录相关 URL、状态和可用证据。如果无法观察响应正文，请说明这个限制。
```

**预期结果:** 诊断依据保留的信号，区分网络、响应和渲染问题。已丢弃或不可访问的内容会被说明为限制。

预期结果是在修改代码前，先调查能够区分不同原因的信号。仅凭内容缺失，不足以认定 backend 失败。

### 验证网络失败后的恢复

在你控制的测试应用中，可以请求一个临时场景：

仅用于你控制的应用和测试环境。Specification 必须标明请求及预期的失败行为。

```prompt
只为 Specification 定义的加载请求模拟错误响应。检查失败提示和重试选项。然后移除临时规则，确认正常流程能够恢复。
保留结果，并在清理网络规则后结束测试。
```

**预期结果:** 测试记录失败和恢复，并移除临时规则。不要让模拟影响无关请求。

预期结果应在隔离场景中覆盖失败和恢复。使用测试 endpoints 和数据；模拟必须足够具体，以免改变不属于该场景的请求。

## 也给人使用的 browser

你也可以把 WebBrowser 当作 Workspace 中的普通页面：打开文档、观看视频，或在 agents 工作时保留参考页面。

YouTube 和其他常见页面是自然用法。Netflix 等流媒体服务可能需要身份验证、DRM、权限或特定系统条件，
因此 Kavor 不保证任何特定服务的播放。

## 共享表面，而不是隐形 browser

agent 和人共享同一个实时页面。你可以看到动作并介入；agent 没有隐藏行为的私有窗口；持久化标签页属于
Kavor 自己的 browser profile，并在其 WebBrowsers 之间共享；外部 Chrome 的扩展、历史和 cookie 不会自动复用。

页面内容是不可信的。WebBrowser 也不是远程 browser 服务，更不是操作机器 filesystem 的通用权限。

### 下载保留在 Web Browser 中

页面触发的下载会直接保存到你的 Downloads 文件夹，不会弹出保存对话框。下载会以文件名和进度显示在 Node 底部的一个栏中：运行期间可以使用 **Cancel**，完成后可以使用 **Open** 和 **Show in folder**。由 agent 发起的下载也使用同一个栏。如果文件是应用或脚本，Kavor 会先询问，然后才会打开它。文件永远不会覆盖已有文件；新副本会加上编号，例如 `report (1).pdf`。

若希望每个文件保存时都询问保存位置，请在 **Settings → Web Browser → Downloads** 中开启 **Ask where to save each file**。该选项默认关闭。`alert` 和 `confirm` 等页面对话框，以及文件选择器，仍会以普通系统窗口打开。

### 弹窗在 Node 旁边打开

当页面打开登录或支付窗口时，Kavor 会为它创建一个锚定在 Node 旁边的弹窗，而不是新标签页，因此页面仍保持与它所打开窗口的联系。普通的新页面链接仍会变成标签页。弹窗位于 Kavor 窗口之上，但不会高于其他应用。当网站将其关闭、你点击 **Close**，或其标签页或 Node 被关闭时，弹窗随之关闭；Esc 不会关闭它。

Node 的地址区域会显示 **Popup open** 以及一个 **Show** 按钮，用于把弹窗带到最前；标签页会显示弹窗标记。带有打开弹窗的标签页不会休眠。弹窗发出的权限请求会在弹窗自身中询问你，与其他权限请求一样。

## 限制与注意事项

### 控制生命周期与音频

在 Node 设置中，**Shutdown** 关闭运行中的页面，**Start** 重新打开 Browser。已保存的标签页和站点数据（如登录）会保留；未提交表单及其他内存状态可能丢失。关闭不等于清除 cookies 或删除 Node。

**Mute browser audio** 将该 Browser 的全部标签页与弹窗静音。音频选择与明确的开启或关闭意图会持久保存；切换 Workspace 或重新挂载 UI 不应撤销这些设置。

活动页面可在可见 Canvas 之外继续供 agent 使用。这不要求保持所有页面与进程运行：需要结束会话时使用 Shutdown，而不要假定离开屏幕就会关闭页面。

CAPTCHA、passkey、网站权限、证书和身份验证提示可能需要你介入。snapshot 引用会在导航或 DOM 变化后过期，
所以应该重新获取 snapshot。网络规则是临时的，测试结束后必须清除。开发 profile 接受自签名、过期和私有
机构签发的证书，这会降低它对恶意网络的防护；在敏感服务中登录前要谨慎。

snapshot 可能省略 cross-origin frame，console 和网络历史也有界限；agent 应报告观察到的证据，而不是编造
无法检查的内容。

在同一窗口切换 Workspace 时，Kavor 会保留当前页面。即使另一个 Workspace 可见，连接的 CodingAgent 也可以
继续操作该页面。关闭标签页、删除 Node 或结束 session 会终止这种连续性。

### 网站权限

当页面请求权限时，例如摄像头、麦克风、位置、通知或设备，Kavor 会在 Web Browser 中显示提示。未经你同意，不会授予任何权限。唯一的例外是页面向剪贴板写入经过清理的文本。其他所有请求都会询问，包括摄像头、麦克风，以及 USB、HID 和串口等设备。只有你可以作答：即使 CodingAgent 正在操作页面，也不能回应权限提示。

Kavor 会为每个网站记住你的回答，无论你是允许还是拒绝，因此不会再次询问该网站。网站即 origin，由协议、主机和端口组成：`localhost:3000` 和 `localhost:5173` 是两个不同的网站。当页面嵌入来自另一网站的框架时，提示会同时注明两个网站，回答则针对这一组合记住。

要查看或撤销已记住的回答，请打开 **Settings → Web Browser**，找到 **Site permissions**。移除某个回答后，需要重新加载页面才会再次被询问。在 **Browser data** 中清除 cookies 和网站数据并不会删除已记住的权限，只能在 **Site permissions** 中删除。

未得到你回答即结束的请求不会被记住。例如，标签页休眠时仍在等待的请求会被拒绝，网站之后可以再次询问。本版本不提供屏幕共享，因此页面无法在 Web Browser 中共享你的屏幕。

### 后台页面可以休眠

页面休眠默认关闭。要开启它，请打开 **Settings → Web Browser**，开启 **Hibernate background pages** 并选择时长：1 h、2 h、4 h、8 h 或 24 h。开启时默认已选中 2 h。该设置适用于所有 WebBrowsers；没有按 Node 设置的规则。

在所选的整段时间内，如果某个标签页一直不是屏幕上某个 WebBrowser 的可见标签页，也没有任何智能体操作过它，该标签页就会休眠。正在播放音频、有进行中的下载或打开了对话框的标签页永远不会休眠。

- **保留的内容：** 标签页的地址、标题和图标，以及 profile 中的 cookies 和站点数据。
- **丢失的内容：** 页面状态（例如已填写的表单或活动连接），以及智能体在该页面上安装的网络规则。不保证后退和前进历史可用。尚未回答的权限请求会被拒绝，且这次拒绝不会被记住。

当标签页变为可见或有智能体操作它时，它会重新加载该地址。在屏幕上，它会显示地址和 **Reloading…**，直到页面出现；当重新加载无法开始时（例如窗口被隐藏），会显示 **Reloads when you open it**。智能体操作会等待页面加载完成后再运行。如果智能体需要网络规则，它会重新安装这些规则。

## Connection 与 Guardrail

直接的 CodingAgent + WebBrowser pair 会把 browser 放入 agent 可达的组件。图中还可以通过有效路径包含
Specification、Files、Terminal、Sticky Note 和其他 CodingAgents；视觉接近或消息提及都不会创建访问权。

WebBrowser 目前没有自己的专用 Guardrail。这不影响图中其他资源的限制：read-only File 仍然只读，Terminal 保持
自身控制，Specification 继续遵守其 lifecycle。

## 继续阅读

- 查看 [Connections 矩阵](./connections.md) 中 CodingAgent + WebBrowser 的契约。
- 阅读 [CodingAgents 如何查看和构建 Canvas](./coding-agents-and-canvas.md)。
- 在[第一个 loop](./first-loop.md)中组合 browser、代码和证据。
- 使用 [Specification](./specification.md) 在测试应用前定义预期行为。
