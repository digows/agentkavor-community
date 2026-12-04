---
id: apply-role
title: "Apply a Role to a CodingAgent"
description: "Assign a Role to a CodingAgent and check its instructions, model, and settings."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/en/docs/apply-role
---

# Apply a Role to a CodingAgent

When one CodingAgent implements a change and another reviews it, repeating their responsibilities in every conversation adds work. In Kavor, you can assign a **Role** to each CodingAgent and check what it received on the Canvas.

A **Role** defines the work a CodingAgent is responsible for. It includes instructions, model and reasoning level preferences, and a visual identity. A **provider** is the AI tool that runs the CodingAgent, such as Claude Code or Codex.

In this example, one CodingAgent implements a small change and another reviews it. Assign **Full-Stack Engineer** to the first, then repeat the steps with **Code Reviewer** for the second.

## Before you begin

Sign in to Kavor and open a Workspace with at least one CodingAgent on the **Canvas**, where Nodes and Connections appear. If you need one, add a CodingAgent from the toolbar and choose **Claude Code**. To try the session, install the provider and sign in to it. You can assign a Role while the CodingAgent is stopped, with the session still closed.

## Assign the implementation Role

If the CodingAgent is still using its default instructions, open the Role selector on the Node before you start.

1. Open the **ROLE** tab in the header of the CodingAgent that will implement the change. If it already has a Role, click **Change Role** to open the list.
2. Search for **Full-Stack Engineer** and select the result. For a first Role, the panel asks **Assign Full-Stack Engineer?**. If you are replacing a Role, it shows both names.
3. Read what will happen and click **Confirm**. If the CodingAgent is stopped, Kavor saves the Role for the next start and leaves the process stopped.

[![The ROLE tab shows the Assign Full-Stack Engineer? prompt and the Confirm button beside the CodingAgent.](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/detail.7c7d937b264b.png)](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/full.848640761304.png)

*The ROLE panel shows the Role to apply and what will happen when you confirm.*

If the CodingAgent is already running, confirming restarts its process immediately and interrupts any turn in progress. Wait for the turn to end if you want it to finish the current task. Depending on the provider and session, Kavor resumes the existing session or opens another that reads the previous conversation. For example, if the installed Claude Code can apply the new Role on resume, the conversation continues in the same session. Read what the panel says will happen before you confirm. If Kavor blocks the change, check the reason there before trying again.

## Check the instructions and model in use

After you confirm, the **ROLE** panel shows what the CodingAgent received.

- Reopen **ROLE** and look for **Full-Stack Engineer**, the Role icon, and the instructions under **Prompt**. The Node adopts the Role's visual identity and keeps any name you gave the CodingAgent.
- See **Role defaults** for the Role's settings by provider. Under **This CodingAgent**, check **Requested**. When **Running** is available, it shows the settings the process is using. Compare the two if you set preferences for this CodingAgent or the provider declined the requested configuration.
- If you have a second CodingAgent, assign **Code Reviewer** to it. The Canvas now shows who implements the change and who reviews it. Each CodingAgent keeps its own process and session.

[Learn how to divide responsibilities on the Canvas](./agents-and-roles.md).
