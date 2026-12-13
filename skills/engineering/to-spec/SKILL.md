---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. The deciding is already done, so synthesize what you know and open no new round of questions. Where the conversation left something unsettled, choose the most likely answer and record it under Assumptions, where the user can correct it after reading.

A session that never saw this conversation builds from the spec. It can explore the codebase and check its own work. It cannot recover what was decided here or why, so that is what the spec carries.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

If the conversation already agreed the seams, use those. If it did not, check with the user that your seams match their expectations before you write. This is the one question to ask: `tdd` and `code-review` both build on the seams, and they are cheapest to change now.

If the conversation agreed feedback loops (the `feedback-loops` skill numbers them), carry them into the Feedback Loops section as they were agreed. Never add a device loop the user did not confirm.

3. Write the spec using the template below.

4. Read the spec against the conversation before you publish it. It is ready when both of these hold:

- every decision the conversation settled is in the spec, or named in Out of Scope;
- every statement in the spec was settled in the conversation, or is listed under Assumptions.

5. Publish the spec to the project issue tracker. Apply the `ready-for-agent` triage label - no need for additional triage.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A numbered list of user stories, one for each distinct thing an actor can do or see once this is built. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

Cover every behaviour the conversation settled. The length follows from the feature: a small feature has few stories. For work with no user-facing behaviour (a refactor, a module boundary), omit this section.

## Implementation Decisions

A numbered list of the implementation decisions that were made, so tickets can refer to them by number. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions
- Anything that needs a person: an approval to ask for, or a step only a person can do

Give each decision its reason, and the alternative that was rejected where the conversation weighed one. The reason lets the implementer make the right call in a case the spec did not foresee, and a recorded rejection keeps a discarded design from coming back.

Name modules, interfaces and behaviour, and leave out file paths and code snippets: they go out of date quickly, and the implementer finds the files faster than a spec can stay accurate.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Left to the Implementer

What the conversation deliberately left open, where the implementer chooses: internal structure, naming, how far to restructure existing code on the way. If existing code is to change as little as possible, say so here.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Feedback Loops

Only when the conversation agreed feedback loops; omit the section otherwise. A numbered list, one entry per loop, so Done When items and tickets can refer to a loop by number. Each entry gives:

- the command or tool calls, and what red and green look like;
- what it proves;
- whether it is a software loop or a device loop (a physical or emulated device), and for a device loop, what it needs and that the user confirmed it;
- **exclusive**, when one device or rig serves it, so only one implementer may use it at a time;
- **to be built**, when the conversation chose to build it; the ticket that builds it blocks the tickets that use it.

A behaviour the conversation agreed to check by hand goes under Implementation Decisions as something that needs a person, not here.

## Done When

A numbered list of the observable results that show the whole spec is built, each with the check that shows it: a test at an agreed seam, a command, a numbered feedback loop, or a scenario to run by hand. Each result is false today. `to-tickets` gives each one to a ticket, and the finished work is reviewed against this list.

## Out of Scope

A description of the things that are out of scope for this spec.

## Assumptions

Everything in this spec that the conversation did not settle and you chose: a seam, a default, the handling of an edge case. Write "None" when there are none.

</spec-template>
