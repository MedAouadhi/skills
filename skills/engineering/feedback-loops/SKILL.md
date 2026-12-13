---
name: feedback-loops
description: Find the feedback loops an implementer agent can run by itself to build, test, verify and validate a planned change, and confirm with the user every loop that touches a device, real or emulated. Use when a grilling session on a plan that agents will build has ended, when the user asks how the agent will check its own work, mentions closing the loop, hardware in the loop, flashing or testing on a device, rig or emulator, or when a spec needs its Feedback Loops section.
---

# Feedback Loops

The plan is settled, and agents will build it. Before it goes into a spec, find out how each implementer will know its work is right **without a person**: a **closed loop**, where the agent changes the code, runs a check, reads the result, and goes again. An implementer with a closed loop iterates until it is done. One without a closed loop stops and waits, or guesses.

## When it runs

Run it only when the plan will be built by agents and some behaviour in it can't be shown by the repo's usual test or typecheck command alone: firmware on a device, an emulator, an external service, a UI, a deploy. When the usual command covers everything, say so in one line and stop. The spec then gets no Feedback Loops section.

## 1. List what must be shown

From the settled plan, list each behaviour an implementer must show working. Each one is a row the loops must cover.

## 2. Find the loops

Finding loops is fact-finding, so it is your job, never the user's. Dispatch a subagent with a fresh context window to search, and give it the list of behaviours. It searches three places:

- **The repos the plan touches**, the current one and any the plan names: test and typecheck commands, CI config, simulator and emulator targets, flashing and log scripts, `README`, `AGENTS.md` and `CLAUDE.md`.
- **Installed skills** whose description names a loop: an emulated device rig, a device-debugging or crash-reading skill, a firmware playbook.
- **Connected MCP tools** the agent can call directly: flash an app, power or reset a device, press a button, read a console, read crash reports or logs.

For each behaviour it reports the loop that would show it: the command or tool calls, what it proves (red while the behaviour is broken, green once it works), how long one run takes, and what it needs (a device, an emulator, credentials, a network). It only locates loops and runs none of them, because a device loop has side effects.

## 3. Sort them

| Kind | What it is | What you do |
| --- | --- | --- |
| **Software loop** | Runs on the agent's machine or in CI, touches no device, and the repo already uses it: a unit test command, a typecheck, a host build, a host-side simulation test. | Accept it without asking. |
| **Device loop** | Flashes, powers, resets, presses or reads a device, physical or emulated. | Put it to the user. Never accept one on your own judgement: a wrong device loop costs a bench, a board, or a whole run of implementers checking against the wrong thing. |
| **Gap** | A behaviour that no loop found covers. | Put it to the user. |

## 4. Confirm device loops and gaps

Put each device loop and each gap to the user with the AskUserQuestion tool, four questions per call. Each question carries the facts the user needs to decide, and its recommended answer comes first, marked (Recommended). Where the tool is not available, ask as numbered text questions instead.

For a device loop, name the loop, what it proves and what it needs. The answers are to use it, to use it with a change the user types, or to drop it, which turns its behaviour into a gap.

For a gap, the answers are:

- **Build the loop.** Building it becomes a ticket in the spec, blocking the tickets whose behaviour it shows.
- **Check by hand.** The behaviour becomes a manual check, listed in the spec as something that needs a person.

## 5. Hand off

The agreed loops are now settled decisions in the conversation. Number them, and give each one:

- the command or tool calls, and what red and green look like;
- what it proves;
- whether it is a software loop or a device loop, and for a device loop, what it needs and that the user confirmed it;
- **exclusive**, when one device or rig serves it, so only one implementer can use it at a time;
- **to be built**, when the user chose to build it.

`to-spec` writes them into its Feedback Loops section, and each item in its Done When list names the loop that checks it.
