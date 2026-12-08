---
id: provider-handoff
title: "Continue work with another provider"
description: "Switch to another AI coding provider on the same CodingAgent and check that your task context carries over."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/en/docs/provider-handoff
---

# Continue work with another provider

You've started a task and want to continue with a different AI coding tool. With **Handoff**, Kavor changes the tool on the same CodingAgent and keeps its position and Connections on the Canvas.

A **provider** is the AI tool that runs a CodingAgent. These steps apply to providers supported by Kavor. The example starts in Claude Code and switches to Codex, with a second CodingAgent for review.

## Before you begin

- Install both providers and sign in to each on the same computer. To follow the example, set up Claude Code and Codex. Use the accounts panel in the header to check access.
- Open a Workspace with a practice project. On its Canvas, have a CodingAgent on the starting provider implement the change. For the review part of the example, add a second CodingAgent with **Code Reviewer**. A **Role** defines the work and instructions for that CodingAgent.
- Click **Relaunch** on the CodingAgent that will implement the change. Complete at least one turn on the starting provider so the new provider has a conversation to read.

### Copy this prompt

Paste it into the CodingAgent running Claude Code. Use a practice Workspace where `README.md` can be created or edited.

```prompt
Add a “How to test” section to README.md without changing any other files. For this turn, only inspect the project and tell me which test command you found. If you didn't find one, say so. Wait for my confirmation before editing.
```

**Expected result.** Claude Code reports the test command or says it didn't find one, and the file stays as it was. Use that reply and the README-only restriction to check continuity later.

## Switch providers manually

Use the provider line when you know which tool you want to continue with.

1. On the working CodingAgent, click the provider line just below its name. The control is called **Continue with another provider**.
2. Select the provider you want to move to, such as **Codex**. Read what will happen and check **Model**, **Permission**, and **Account** when they appear. If the provider is under **Needs setup**, install it or sign in as indicated.
3. Click **Switch to** followed by the provider name, such as **Switch to Codex**. If a turn is in progress, Kavor waits for it to finish. If the CodingAgent is idle, switching starts immediately.
4. Check that the same Node shows the new provider and still has its Connections. On the first visit, the new provider opens its own session and can read what the previous provider saved. The original native session stays with the starting provider. If the new provider fails to start, check the message on the Node and see which provider is in use.

![Codex appears in the CodingAgent header. The Connection is still visible, and the reply identifies the README restriction.](https://media.agentkavor.com/releases/3.0.0/guides/switch-coding-agent-provider/poster.54ce5f268e13.png)

*In this example, the same CodingAgent switches from Claude Code to Codex and recalls the restriction from before the switch.*

[Watch a provider Handoff](https://agentkavor.com/en/videos/switch-coding-agent-provider)

## Check that the new session has the context

The new provider in the header confirms the switch. To see if it recovered the task, ask the same CodingAgent for a summary before you approve the next action. In this example, paste the prompt below once the Codex session is ready.

```prompt
Before editing, summarize the restriction and next step we agreed on in the previous conversation. Wait for my confirmation.
```

**Expected result.** Codex identifies that the work is limited to `README.md` and explains what still needs to happen. If the reply misses the restriction, restate it before you allow edits. If you manually switch back to a provider this CodingAgent has used, Kavor resumes that provider's earlier session with access to what happened since you left.

## When Kavor can switch automatically

If a provider runs out of capacity, Kavor can look for an alternative at the end of a turn. Account rotation takes priority and uses a different login with the **same provider**. Automatic Handoff switches **providers** once Kavor confirms that the eligible accounts on the current provider have no capacity left. A fixed account, an inconclusive usage reading, or remaining capacity can keep the CodingAgent where it is.

1. In the provider line menu, check **Automatic provider handoff** for this CodingAgent.
2. For **Workspace providers**, open each provider's accounts panel in the header and turn on **Provider Auto Handoff** for the starting provider and at least one destination. These switches start off. To use a list of your own, click **Change in Settings**, open **Collaboration**, and select **This CodingAgent's list**. Check the starting provider and all allowed destinations.
3. The destination must be installed, signed in, and have capacity available. With a Role, automatic Handoff uses a provider that this CodingAgent has never visited, if Kavor can confirm a model and reasoning level combination for the account. If Kavor verifies that the combination is unavailable, it may ask for a substitute.

To verify an automatic switch, check whether the same Node shows a different provider. If there is no eligible destination, the current provider stays in use.

![The Collaboration settings show Automatic provider handoff on and the Workspace providers and This CodingAgent's list options.](https://media.agentkavor.com/releases/3.0.0/guides/automatic-handoff-settings/image.855559f043a9.png)

*In Collaboration, choose which list supplies the providers allowed for automatic Handoff.*

[Learn about accounts and rotation within a provider](./coding-agent-accounts.md). [Explore the CodingAgent controls](./coding-agent.md).
