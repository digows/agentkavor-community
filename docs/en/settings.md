---
id: settings
title: "Settings in Kavor: categories, scope, and data retention"
description: Find every Kavor setting, see whether it applies to the Workspace or to all of Kavor, and control how long data is kept.
kind: guide
lastReviewedAt: 2026-12-06
canonicalUrl: https://agentkavor.com/en/docs/settings
---

# Settings in Kavor: categories, scope, and data retention

Settings gathers Kavor's preferences in a single window. The left column separates what applies to the open Workspace
from what applies to all of Kavor, and the **Storage & retention** page shows how much space each kind of data takes
up and how long it is kept.

## Open Settings

Click the **Settings** button in the Workspace header. The window opens over the app and closes with **×**, **Esc**,
or a click outside it.

The first time, it opens on **Details & roots**. After that, it reopens on the last category you used.

When an update is ready, the **System** category shows a cyan dot, and the header button keeps its update indicator.

## What applies to the Workspace and what applies to all of Kavor

The left column has two groups:

- **WORKSPACE**, with the name of the open Workspace right below it. Settings here apply only to that Workspace.
- **KAVOR**. Settings here apply to every Workspace.

Each page's subtitle repeats the scope: "Applies to" followed by the Workspace name on Details & roots and "Applies to all
Workspaces" on the pages in the Kavor group.

When a setting has a different scope from the page it sits on, it carries the **This Workspace** badge next to its
name. Today this happens only with **Workspace effects**, in Appearance & performance: the effects are stored per
Workspace, even though the page applies to all of Kavor.

## Categories

| Category | Group | What it contains |
| --- | --- | --- |
| **Details & roots** | Workspace | **Workspace details** (the name shown in the header and in the Workspace switcher, and the Workspace root folder), **Documentation roots**, and **Diagrams folder**. |
| **Appearance & performance** | Kavor | The **Performance profile**, which limits optional effects across all of Kavor, and **Workspace effects**, stored per Workspace. **Reduced**, and **Auto** when rendering is limited, also keeps 2,000 lines of history in new Terminals and does not show images inside terminals. |
| **Agents** | Kavor | Hibernation of idle CodingAgents. |
| **Web Browser** | Kavor | **Browser data**, for clearing history, cached files, cookies, and site data from the profile shared by the Web Browsers, **Site permissions** (the list of remembered answers, reviewed and revoked there), and hibernation of background pages. |
| **Storage & retention** | Kavor | The retention limits for each kind of data and manual cleanup. See [Storage & retention](#storage-retention). |
| **Privacy** | Kavor | The preview of the agent's last response in system notifications, and sending anonymous usage and performance analytics. |
| **System** | Kavor | **Background operation**, **Software update** (including **Include unstable releases**), and build information. |

Moving a setting to a new place did not change its behavior: each one is still saved and applied as before.

For roots and the Diagrams folder, see
[Specification](./specification.md#organize-specifications-and-diagrams-with-documentation-roots) and
[Diagrams](./diagrams.md). Provider accounts live in the **Accounts** group in the header, not in Settings; see
[CodingAgent Accounts](./coding-agent-accounts.md).

## Storage & retention

By default, Kavor limits how much data it keeps. Without this cleanup, old messages, migration backups, and caches
grow without end. Retention is already on in a new profile, and you can change each limit on this page.

### What each row controls

| Row | Default | Options |
| --- | --- | --- |
| **Messages between CodingAgents** (with each message's recipients) | 180 days | 30, 90, 180, or 365 days, or Forever |
| **Channel messages** | 180 days | 30, 90, 180, or 365 days, or Forever |
| **Migration backups** | The 3 most recent | Last 1, Last 3, or Last 5 |
| **Web Browser cache** (HTTP and code cache of the shared profile) | 1 GB | 256 MB, 512 MB, 1 GB, or 2 GB |
| **Kavor Code Cache and GPU caches** | 512 MB in total | 256 MB, 512 MB, or 1 GB |
| **Terminal recovery and history of deleted Nodes** | Removed at the next cleanup | No option |
| **Crash reports** | 30 days | 7, 30, or 90 days |

How each limit works:

- **A message's age counts from when it was created.** A message between CodingAgents older than the limit is deleted
  together with its recipients.
- **Channel messages** include the Channels' processing records and the Agent's transcript. A removed message goes
  together with the request to the Agent, the Agent's response, and the attachment records. WhatsApp attachments still
  expire after seven days, as before.
- **Migration backups** are the `kavor.before-schema-v*` copies Kavor creates before migrating the database. The most
  recent ones are kept, within the limit. Other `kavor.before-*` files, such as copies you made by hand, are never
  touched.
- **A cache over its limit is emptied entirely**, because there is no way to remove only the oldest entries.
- **Kavor Code Cache and the GPU caches** stay open while Kavor runs. When they exceed the limit, they are emptied the
  next time Kavor starts. Their size drops after that restart, and the row shows no space freed by the cleanup.
- **What remains of a deleted Terminal**, its recovery and history, is removed at the next cleanup.

Space freed inside Kavor's database is reused by the database itself. That is why the page reports what was deleted,
and the database file does not shrink.

### Never deleted

- a message whose delivery is held, queued, or not yet delivered;
- an unfinished Channel conversation, such as a pending question;
- a message cited in the reply history of an unfinished delivery, or in a provider handoff in progress, until that
  finishes;
- Web Browser cookies and site data;
- the recovery and history of a Terminal that still exists;
- the backup Kavor is restoring or migrating from.

The page footer summarizes this list.

### When an older message has already been removed

A newer message can reply to one that retention has already deleted. The newer message stays; in the reply history,
the old message's place shows **Earlier message removed by retention**. Reading the session or the message still
works.

Replying directly to a removed message fails with an error saying the message no longer exists, and nothing is sent.
This applies to messages between CodingAgents and to Channel messages.

### When cleanup runs

The first cleanup runs 10 minutes after Kavor starts, and each following one every 24 hours. It runs in the background,
without freezing the interface or delaying message delivery.

A changed limit takes effect from the next cleanup. Until then, the row shows **Applies at the next cleanup**. Changing
a limit does not ask for confirmation, because nothing is deleted at that moment.

### Clean up now

1. Open **Settings → Storage & retention**.
2. Click **Clean up now**.

While cleanup runs, the button is disabled and shows **Cleaning up…**. When it finishes, the top of the page shows
something like "Last cleanup: today 09:12 · freed 412 MB". In the table, each row's size is updated, and below it
you see how much that row freed, such as "−120 MB last cleanup".

Before the first cleanup, the top shows **No cleanup yet**. A size still being measured appears as "—", and a size
that cannot be read appears as **Unavailable**.

### If cleanup fails

The top shows **Last cleanup failed** with the reason. The data stays as it was: cleanup never deletes only part of a
message and its recipients. A failure in one row does not stop the other rows from being cleaned up.

## Limits

- Retention does not delete the native transcripts of provider CLIs, such as those from Claude Code or Codex.
- Cookies and site data are removed only when you use **Browser data**, in **Web Browser**.
- Kavor's database file does not shrink after a cleanup; the space is reused internally.
