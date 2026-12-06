---
id: specification
title: "Specification in Kavor: think carefully once, implement better"
description: Structure intent, decisions, and criteria in durable Markdown, organize multiple roots, and guide the Specification lifecycle.
kind: guide
lastReviewedAt: 2026-10-30
canonicalUrl: https://agentkavor.com/en/docs/specification
---

# Specification in Kavor: think carefully once, implement better

A Specification turns intent into a durable contract that humans and CodingAgents can read, discuss, implement,
and review without depending on the memory of a single conversation.

It can define architecture, an integration, domain modeling, a feature, a module, or a bounded set of fixes. Its size
can vary; its responsibility does not: explain what must be true before the work is considered complete.

![A Specification, a CodingAgent, and a Sticky Note keeping the contract and observations on the same Canvas](https://media.agentkavor.com/demos/spec-agent-notes/poster.463994b8b377.jpg)

[See the Specification, agent, and notes working together →](https://agentkavor.com/en/videos/spec-agent-notes)

## The source of truth is a file

A Specification's content lives in Markdown inside your Workspace. The file is yours: open it in Kavor, edit it with
other tools, version it in Git, and let CodingAgents read it directly.

Kavor keeps only operational metadata around that source, such as identity, status, and outputs. Frontmatter
preserves the identity used to follow a Specification when its file is moved or renamed.

Do not manually edit fields controlled by Kavor in the frontmatter. Write the contract in the body; let product
operations update identity and lifecycle.

## Write it yourself or with a CodingAgent

You can start manually or co-author it with a CodingAgent. For a difficult subject, a planning-focused session and
more reasoning capacity before implementation may be worthwhile.

A good starting point is:

Paste into a planning session. Replace X with the concrete subject and Y with the Specification name; identify an existing Specification rather than creating another for the same work.

```prompt
Interview me about subject X so we can write Specification Y. Separate verified facts, decisions, assumptions,
non-goals, failure scenarios, and observable acceptance criteria. Do not treat the document as Ready while any
unresolved decision could change the solution.
```

**Expected result:** An interview exposes open decisions and guides a verifiable contract. Writing it neither authorizes implementation nor makes status proof of completeness.

Better thinking here can reduce rework, wasted context, and ambiguous implementation. It does not guarantee lower
cost: a bad Specification remains bad even when it is long or written by an expensive model.

## A minimum contract that can guide work

A useful Specification normally includes:

- context and the current problem;
- objective and definition of success;
- non-goals that bound scope;
- decisions and constraints;
- the intended approach when already decided;
- observable acceptance criteria;
- relevant failure scenarios and risks;
- open questions;
- references to code, ADRs, issues, or other Specifications.

The document does not need a fixed ritual when the Workspace has a better convention. It must, however, distinguish
decisions from hypotheses and let someone assess the result without reconstructing the original conversation.

## Lifecycle is guidance, not decoration

Kavor uses five states:

| State | Practical meaning |
| --- | --- |
| **Draft** | The problem is still being investigated, discussed, or decided. |
| **Ready** | The contract has enough information to start implementation safely. |
| **In progress** | Work authorized by the Specification is under way. |
| **Blocked** | A concrete condition prevents meaningful progress. |
| **Done** | The objective has been achieved and no work required by the contract remains. |

Status is deliberately advisory. Kavor does not turn Markdown checkboxes into a proprietary system or prove by
itself that every criterion was satisfied. Treating work as Done still requires evidence and judgment.

A strong practice is to separate authorship, implementation, and review. The CodingAgent that helped write the
contract can clarify it; another implements; an independent Reviewer compares the result with its criteria.

## Organize Specifications and Diagrams with Documentation roots

A Workspace can keep documentation in more than one folder. **Documentation roots** are shared discovery roots for
Specifications and Diagrams. This helps when a project separates product, engineering, operations, or module decisions.

Open **Settings → Details & roots** and use **Documentation roots** to add, remove, or reorder folders. Roots are:

- relative to the Workspace directory;
- ordered;
- unique and non-overlapping;
- limited to 32 per Workspace.

The Workspace starts with `docs`. If you use `.` as a root, it must be the only one because it already covers the entire Workspace.

The first root is **Primary** and receives new Specifications by default. Reordering changes that default destination;
it does not move existing files. Removing a root does not delete its files either. Specifications outside configured
roots leave the listing and their Nodes become inactive; they can return when the root is added again.
A Diagram outside the roots remains usable on the Canvas through its explicit path, although it does not appear in
the Diagrams panel's discovery listing.

When more than one root exists, the Specifications panel groups first by root and then by actual filesystem folders.
The Canvas does not create a parallel taxonomy: organization remains the file structure you already own.

### A simple root layout

```text
docs/         general product decisions and contracts
specs/        features and integrations being implemented
marketing/    campaigns and editorial experiments
operations/   maintenance and operational changes
```

Do not create roots only to shorten a list. Use them when each folder represents a durable boundary that humans and
agents can understand.

To create through the interface, the **Spec** toolbar action opens inline creation in the Specs panel.
The form uses the first configured root without an additional folder field; with Workspace defaults, the destination
is `docs/`. Dragging the toolbar item onto the Canvas preserves the chosen position until you confirm creation.

The same Settings page contains **Diagrams folder**, a folder relative to the first root. It determines where
new Diagrams are created without changing the destination for Specifications. The default `diagrams` results in
`docs/diagrams/` with the `docs` root; `architecture/diagrams` is an example of a valid subfolder. Settings shows the
calculated destination. Changing the folder does not move existing sources. See [Diagrams](./diagrams.md) for creation,
discovery, and examples.

## What a Specification gains from the graph

A Specification accepts two direct Connections:

- **Specification + CodingAgent** puts the contract within the agent's reach and enables lifecycle and outputs. The
  Connection may carry `specification_read_only`.
- **Specification + Terminal** exports the Markdown file's canonical absolute path through an environment variable
  configured on the Connection.

Other CodingAgents in the same component can also reach the Specification through valid paths. You do not need to
repeat a direct Connection for every participant unless it improves topology readability or needs a Guardrail for
that specific pair.

## Three uses that justify a Specification

### Architectural foundation

Record invariants, allowed dependencies, security boundaries, migration strategy, and verifiable criteria. The
document can guide later features without requiring every agent to rediscover the foundation.

### Feature with independent implementation and review

A Spec Writer exhausts decisions and moves the contract to Ready. An Implementer works from it. A Reviewer checks
behavior, failures, and evidence. Outputs keep commits or other results attached to the work.

### A bounded series of fixes

When several defects share a cause or surface, a Specification can define expected behavior, the exact correction
set, and regression tests. If it becomes an endless bug list with no shared boundary, it has lost its role as a
contract.

## A practical graph

```text
Spec Writer — Specification — Implementer — Reviewer
                        │
                     Terminal
```

The Spec Writer records decisions. The Implementer executes only a Ready contract. The Reviewer compares results
and criteria. The Terminal provides evidence. The decision to treat the work as Done remains human.

## Example: a small Specification ready to implement

Consider a form that accepts an invalid email address. Instead of asking only to “improve validation,” record a
contract that allows implementation and review without guessing what you meant:

```markdown
# Registration email validation

## Problem
The form submits invalid addresses and only shows the failure after the server responds.

## Objective
Show the error before submission and keep the valid path working.

## Out of scope
Redesigning the form, changing authentication, or replacing the validation library.

## Acceptance criteria
- An empty field shows a message and does not send the registration request.
- An invalid address shows a message and does not send the registration request.
- A valid address sends a single request with the expected data.
- The user can correct the address and try again.

## Verification
Tests for the three scenarios and a reproduction of the flow in the application.
```

“Validation works” does not allow an independent review. “An invalid address does not send the request” defines
something the Reviewer can observe. This example is illustrative: adapt the validation rules to your product's real
contract before moving to Ready.

When finished, ask the Builder to record the commit or produced files in the Specification outputs. Ask the Reviewer
to state which criteria were verified, through which command or interaction, and what remains outstanding. A durable
reference to the deliverable and evidence for the criteria support the decision to move to Done.

## What to avoid

- Leaving Draft because the text looks long, without resolving decisions that change the solution.
- Keeping analysis, Specification, implementation, and review in the same session for convenience.
- Writing criteria such as “works correctly” or “has good performance” without an observable result.
- Editing Kavor-controlled frontmatter as ordinary content.
- Treating status as automatic proof of quality or completion.
- Creating overlapping roots or multiple roots without a durable editorial boundary.
- Keeping the only relevant decision in a conversation or message the next participant will not find.

## Before moving to Ready

Confirm:

- are the problem, objective, and non-goals clear?
- are facts, decisions, and hypotheses separated?
- have relevant failure scenarios been addressed?
- can acceptance criteria be verified?
- will the Implementer know what may and may not change?
- can the Reviewer assess the result without inheriting the author's reasoning?
- have questions that could change the solution been answered?

A good Specification does not try to predict every line of code. It removes enough ambiguity for execution and
review to be independent, verifiable, and recoverable.

Continue with [Close your first loop in Kavor](./first-loop.md), choose participants in
[CodingAgents and roles](./agents-and-roles.md), or review the [Connections matrix](./connections.md).
