---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

A session that never saw this conversation picks each ticket up. Write every ticket so that session can finish it from the ticket and its spec alone.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but complete path through every layer (schema, API, UI, tests). A horizontal slice of one layer cannot be checked until the other layers land, so its ticket has nothing of its own to demo
- A completed slice is demoable or verifiable on its own
- Any prefactoring should be done first

</vertical-slice-rules>

**Size a ticket by what it must be on its own**: a change that can be reviewed, verified and landed without its siblings. Every extra ticket costs a cold start that explores the codebase again, a merge, and a blocking edge, so keep work in one ticket when it needs the same understanding of the code. Split when the parts can be built at the same time, when one part needs a person, or when the ticket would be too large to review or verify in one sitting. Aim for the fewest tickets that keep every slice demoable.

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

Tickets with no edge between them may be built at the same time. So also add an edge between two tickets that would collide when built side by side (they edit the same files, or each adds a migration to the same schema), even though neither needs the other's behaviour.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

**Cover the source.** When the source is a spec, every user story, implementation decision and Done When item is taken on by a ticket, or named as left out. A decision that binds several tickets is listed on each of them.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work
- **Covers**: the spec's stories, decisions and Done When items it takes on, by number

Below the list, name anything in the source that no ticket covers, and any of the spec's Assumptions the breakdown rests on.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it, or that it would collide with?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown. This is the one approval: once it is given, publish every ticket without checking in again.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-matt-pocock-skills` configured; the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file, because agents working in parallel would write over each other.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. If the source was an existing issue, make each ticket its sub-issue (tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Leave any parent issue open and unedited.

Publishing is the end of this skill. Building the tickets belongs to `/implement` or `/implement-spec`.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Why:** what this slice is for, in a sentence or two, so the implementer can judge a case the ticket did not foresee.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

**Spec:** the spec's reference, and the numbers of the decisions that bind this ticket. Omit when there is no spec.

- [ ] Acceptance criterion 1 (the check that shows it)
- [ ] Acceptance criterion 2 (the check that shows it)

**Out of scope:** what this ticket leaves to its sibling tickets or to later. Omit when nothing nearby could be mistaken for part of it.

</local-ticket-template>

<issue-template>

## Parent (optional)

The parent issue's title followed by its reference on the tracker.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Why

What this slice is for, in a sentence or two, so the implementer can judge a case the ticket did not foresee.

## Spec decisions (optional)

The numbers of the spec decisions that bind this ticket. Omit when there is no spec.

## Acceptance criteria

- [ ] Criterion 1 (the check that shows it)
- [ ] Criterion 2 (the check that shows it)

## Out of scope (optional)

What this ticket leaves to its sibling tickets or to later. Omit when nothing nearby could be mistaken for part of it.

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

The finished ticket is checked against its acceptance criteria, so each one has to be able to fail. Write each as an observation that is false at the commit the implementer starts from and that this ticket alone makes true. Name the check where you know one: a test at the agreed seam, a command, a scenario to run by hand. A criterion that restates the request, or that another ticket's work satisfies, grades nothing.

Point to spec decisions by number and leave their text in the spec, so each decision is written in one place.

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
