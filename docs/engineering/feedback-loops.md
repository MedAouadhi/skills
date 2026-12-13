## What it does

`feedback-loops` works out, before a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) is written, how each implementer [agent](https://www.aihero.dev/ai-coding-dictionary/agent) will know its work is right without asking you. It looks for a **closed loop** per behaviour: something the agent can run by itself after a change, read the result of, and run again until the behaviour works. Then it hands the loops it agreed with you to [to-spec](https://aihero.dev/skills-to-spec).

It never accepts a loop that touches a device on its own judgement. A loop that only runs software and that the repo already uses goes in without a question. A loop that flashes, powers, resets or reads a device, physical or emulated, is put to you to confirm, because an agent that iterates against the wrong rig, or a loop that only looks like it covers the board, wastes a whole implementation run. It also only finds loops and runs none of them while you are still planning.

## When to reach for it

Type `/feedback-loops`, or the agent reaches for it automatically when a task fits. In the main flow you rarely type it: [grill-with-docs](https://aihero.dev/skills-grill-with-docs) runs it when its interview ends, [grill-me](https://aihero.dev/skills-grill-me) does the same when a repo is under the [session](https://www.aihero.dev/ai-coding-dictionary/session), and [wayfinder](https://aihero.dev/skills-wayfinder) runs it on a grilling ticket whose question is how the work will be checked.

It only does something when the plan will be built by agents and the repo's usual test or typecheck command can't show all of it:

| The plan involves | What happens |
| --- | --- |
| Only code the usual test command already covers | It says so in one line and stops. The spec gets no Feedback Loops section |
| Firmware, a device or an emulated rig | It runs, and every device loop comes to you |
| An external service, a UI or a deploy | It runs. Existing software loops go in silently; gaps come to you |
| A single bug you are chasing, not a plan | Not this skill: [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) builds a tight loop for one failure |
| One behaviour you want built test-first, now | Not this skill: [tdd](https://aihero.dev/skills-tdd) |

## Where it looks, and what comes to you

A [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) with a fresh [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) searches three places for loops: the repos the plan touches (test commands, CI config, emulator targets, flashing and log scripts), the installed [skills](https://www.aihero.dev/ai-coding-dictionary/skill) that describe a loop (an emulated device rig, a device-debugging skill), and the connected [MCP](https://www.aihero.dev/ai-coding-dictionary/mcp) [tools](https://www.aihero.dev/ai-coding-dictionary/tool) an agent can call directly, such as flashing an app or reading a console. Each loop it finds lands in one of three places:

| What it found | What happens |
| --- | --- |
| A **software loop** the repo already uses | Goes into the plan without a question |
| A **device loop**, physical or emulated | You confirm it, change it, or drop it |
| A **gap**: a behaviour no loop covers | You choose: build the loop as a [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) that blocks the work needing it, or check it by hand as a step only a person can do |

## What the implementers get

The agreed loops become a numbered **Feedback Loops** section in the spec, and each Done When item names the loop that checks it. [implement](https://aihero.dev/skills-implement) and [implement-spec](https://aihero.dev/skills-implement-spec) tell their implementers to run those loops themselves as they build, so the implement, test, verify cycle closes inside one agent run instead of waiting for you at the end. A loop with one device behind it is marked **exclusive**, and `implement-spec` lets only one implementer hold it at a time while the others keep building against their software loops.

## Common questions

**How is this different from `tdd` or `diagnosing-bugs`?**
They work at different times. `tdd` builds a red-green loop at an agreed seam while the code is being written, and `diagnosing-bugs` builds one tight loop for one known failure. `feedback-loops` runs earlier, at planning time, and finds which loops already exist for a whole plan, including the ones outside a test runner (an emulator, a device, a console), so the spec can name them before anyone builds.

**Why doesn't it run the loops to prove they work?**
Because a device loop has side effects (it flashes, powers or resets something), and planning is the wrong moment to take over a bench or a rig. It locates loops and puts the ones that touch a device to you. A loop that turns out to be broken surfaces during implementation, where an implementer reports it like any other failed check.

**Does an emulated device count as hardware?**
Yes. Any loop that drives a device, physical or emulated, is confirmed with you. An emulator is closer to a test runner than a bench is, but whether it is faithful enough for a given behaviour is your call, not the agent's.

## It's working if

- At the end of a grilling session on firmware or device work, you get a short last round about loops, and every question in it names a concrete command or tool call.
- No device loop reaches the spec without you having picked it.
- On a plain library change, it says one line and gets out of the way.
- The spec's Done When items each point at a numbered loop, a test, or a check by hand, and none of them reads "verify it works".
- Implementers' traces show them running the device loop themselves, one at a time, rather than handing the hardware check back to you at the end.

## Where it fits

`feedback-loops` is a chain step between the interview and the spec:

```txt
grill-with-docs → feedback-loops → to-spec → to-tickets → implement → code-review → retro
```

Its neighbours are [grilling](https://aihero.dev/skills-grilling), whose interview settles the plan this skill finds loops for, and [to-spec](https://aihero.dev/skills-to-spec), which writes the agreed loops into the spec. For the rest of the map, [ask-matt](https://aihero.dev/skills-ask-matt) routes over the whole set.
