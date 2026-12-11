---
id: what-is-kavor
title: What is Kavor?
description: Understand Kavor's local-first visual system for coordinating coding agents and durable engineering context.
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/en/docs/what-is-kavor
---

# What is Kavor?

Kavor is a local-first visual system for coordinating coding agents and the engineering work around them. It keeps
context visible on a Canvas instead of burying it in unrelated chats and terminals.

Coding agents made implementation cheaper. They did not remove the need to frame the problem, preserve context,
review evidence, make decisions, and understand who can act on what. Kavor gives that work an explicit structure.

## How Kavor works

A Workspace starts from a directory you choose. On its Canvas, you add Nodes for the resources and participants in
the work: Specifications, Files, Sticky Notes, Terminals, WebBrowsers, Triggers, and CodingAgents. Connections form reachable components. A
CodingAgent can work with any Node in its component without a direct Connection. Parameters and Guardrails remain
attached to specific Connections when configuration or a stronger boundary is required.

One CodingAgent can implement a Specification, another can review the result, and a third can prepare the release.
The Specification and evidence remain in the Workspace after any individual agent session ends. You can inspect the
graph, intervene, and decide what is accepted.

[![Kavor Canvas with connected CodingAgents, Specifications, Files, Sticky Notes, and Terminals](https://media.agentkavor.com/demos/canvas-overview/workspace.8f917eaa5261.jpg)](https://agentkavor.com/en/videos/overview)

[Watch a real Kavor Workspace in 38 seconds →](https://agentkavor.com/en/videos/overview)

## Core vocabulary

- **Workspace** — the Kavor environment rooted in a directory you choose.
- **Canvas** — the visual surface where work is organized.
- **Node** — a first-class item on the Canvas, such as a CodingAgent, Specification, Sticky Note, Terminal, File,
  WebBrowser, or Trigger.
- **Connection** — an explicit, undirected relationship that joins Nodes in a reachable component.
- **CodingAgent** — an agent provider running as a participant in the Workspace.
- **Specification** — a durable Markdown contract for intent, constraints, and acceptance criteria.
- **Guardrail** — a user-owned restriction applied to a Connection.
- **Sticky Note** — shared informal working memory for decisions, observations, and next steps.
- **WebBrowser** — real Chromium pages that a human and CodingAgent can observe and operate in the same live state.
- **Trigger** — a visible cause of activity; Schedule is its available source for time-based actions.

## The web is part of the graph too

A WebBrowser keeps real pages on the Canvas. Connected to a CodingAgent, it lets the human and agent work with the
same tabs, navigation, and visible state instead of reducing the web to text pasted into a conversation. When you
switch Workspaces, the page can stay alive and return in the same state.

[![Kavor WebBrowser connected to a CodingAgent operating the same page](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)](https://agentkavor.com/en/videos/web-browser-node)

[See the WebBrowser in action →](https://agentkavor.com/en/videos/web-browser-node)

## What stays local

Kavor is local-first. Your Workspace, repositories, files, terminals, and provider sessions remain under your control
on your machine. The graph expresses authorization inside Kavor; it is not a reason to copy private Workspace
content into public services.

Local-first does not mean that nothing leaves the computer: harnesses use the services you configure. With Channels, messages use the Channel service and attachments use temporary Kavor-managed storage. Check content before sharing it.

## Agent Kavor and Channels

The Canvas organizes work; **Agent Kavor** lets you keep talking to your CodingAgents through **Channels**. WhatsApp is the first available: choose a Workspace and agent in a personal conversation or use a dedicated project group to send requests, answer questions, and receive results.

Work stays on your desktop, which must remain running, signed in, and online. A Channel is neither a Node nor a Connection and does not expand agent permissions.

[Set up Agent Kavor through WhatsApp →](./agent-kavor.md)

## A useful first loop

Start small: connect one Specification to one CodingAgent and one Terminal. Ask the CodingAgent to implement the
contract, inspect the evidence, and keep the decision in the Workspace. Add reviewers and richer loops only when the
work benefits from them.

[Follow the complete first-loop tutorial](./first-loop.md) to add implementation, review, shared evidence, and a
human decision.

When you want the CodingAgent to help build the structure, learn [how CodingAgents see and build the
Canvas](./coding-agents-and-canvas.md). To start work on time, learn [Schedule](./schedule.md).

Want a ready-to-use request? [Copy the first-loop prompt](./first-loop.md#prefer-to-build-it-with-help), adapt the task, and check preparation and expected results before sending it to the CodingAgent.

## One application, multiple Workspaces

You can open different Workspaces in independent windows and distribute them across monitors. Each window keeps its
own Canvas and sessions while the application continues to use one shared runtime.

![Multiple Kavor Workspaces open in different windows](https://media.agentkavor.com/releases/1.3.0/multiple-workspaces/overview.baa20506a993.jpg)

[Download Kavor](https://download.agentkavor.com/en) or read the [release notes](./release-notes/index.md).

## Clone a Workspace

**Clone Workspace** makes a copy of a Workspace in another folder. The original is never changed. Open it from the Workspaces panel in the header: each Workspace row has a **Clone Workspace** action, next to Open in a new window, Archive and Delete.

The dialog asks for a name, which starts as the source name with "copy" added, and a **Destination folder**. Choose an existing folder that no Workspace uses. The destination cannot be inside the original Workspace's folder, and it cannot contain it; Kavor says so under the folder and keeps Clone disabled until you pick another.

Then choose **What to copy**. Every option is checked when the dialog opens; uncheck what you do not need, or use **Clear all**:

- **CodingAgents**: each CodingAgent with its provider, Role, account, Git choice and settings. The clone starts a new session.
- **Terminals**: each Terminal with its settings. It starts a new shell.
- **Web Browsers**: each Web Browser with the addresses of its open tabs. No browser data is copied; the clone's Web Browsers share the logins of every Web Browser in Kavor.
- **Sticky Notes**: each Sticky Note with its content.
- **Triggers**: each Trigger with its schedule and target. They always arrive **paused**; turn them on in the clone.
- **Specifications and files**: each Specification, File, Diagram and Text Document Node, with its file at the same path inside the destination.
- **Workspace settings**: account settings, Handoff settings, documentation roots and the diagram folder.

Connections are copied when both of their Nodes are copied. A Connection to a Node you left out is left out too, and the dialog says so. A CodingAgent that works in its own worktree is copied into the shared folder of the same repository in the destination.

**Never copied:** CodingAgent conversations, messages, provider sessions and Specification outputs; Terminal output; browser data, which the clone's Web Browsers replace with the logins they share with every Web Browser in Kavor; Trigger firing history; and the Workspace's WhatsApp group. The clone is another Workspace, so set up its own group in **Channels**.

Two things to check before you clone:

- If a file that the clone would write already exists at that path in the destination, the dialog lists those paths and the confirm button reads **Clone and overwrite N files**. The overwritten files are replaced.
- A Specification, File, Diagram or Text Document Node whose file lies outside the Workspace folder cannot be cloned. The dialog names the Node; uncheck **Specifications and files** to clone without it.

A clone is all or nothing. If it fails, Kavor undoes everything it wrote, including any file it had overwritten, and leaves the original unchanged. When it finishes, the window switches to the clone and shows a notice; nothing starts by itself.
