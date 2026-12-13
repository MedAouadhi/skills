---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work. The run is done when every ticket is merged and resolved, or reported as blocked, and every item in the spec's Done When list has been checked.

The user started the whole spec, so carry it through without pausing between tickets to report progress or to ask whether to continue. Stop for the user only when a decision is theirs and no ticket can move without it.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed. Read the graph from the tracker once, then keep the frontier yourself from what has merged into the integration branch: a tracker usually counts a blocker as open until its PR merges, which is after this run.

## Who does what

You coordinate: you hold the graph, start the work, land it and check it. Each ticket goes to an **implementer subagent**, because the tickets are independent slices that can be built at the same time and each one needs deep context of its own. Hand anything else that takes real reading or debugging to a subagent too, so your own context lasts the whole spec. Do the short things yourself: a clean merge, running the checks, updating the tracker. Start every subagent with a fresh context window.

Run **implementer subagents** in the background where possible, one for every ticket on the frontier.

Brief each subagent with **context pointers**: to the spec, its ticket, the notes directory and previous commits. Don't duplicate information already available via pointers.

Ask each implementer to report what it changed, each check it ran with its result (a skipped test counts as not run), anything it did differently from the ticket or the spec, and anything it noticed outside its ticket. Treat that report as a claim: the checks you run after the merge are what show the ticket is done.

## Steps

1. Read the spec and tickets to understand the task graph. A ticket that needs a person is not yours to build: leave it, and count the tickets it blocks as blocked. If the spec has a Feedback Loops section, note which loops are **exclusive**.

2. Create a **notes directory** outside the repo that every subagent can read and write. Each subagent reads it before starting and adds what a later subagent would need: a name others must share, a gotcha, a choice it made where the spec left one open.

   (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation - and save its markdown notes there. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket, at the seams the spec agreed;
   - runs the spec's feedback loops that cover its ticket itself, as it builds, not only at the end;
   - holds an **exclusive** loop only while running it: it takes the loop by creating a lock file named for the loop in the notes directory, waits while another implementer's lock is there and keeps building against its software loops meanwhile, and deletes its lock as soon as the run ends;
   - stays inside its ticket, and writes what it finds outside it to the notes directory, because another implementer may be changing that code at the same time;
   - reports what it found, without building something else, when the ticket cannot be built as written (it contradicts the spec or the code, or a criterion cannot be met);
   - merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** reports done, merge its branch into the integration branch and run the checks there: the ones the ticket's acceptance criteria name, the feedback loops they point at (taking an exclusive loop's lock like any implementer), and the project's usual ones. Delete any lock a finished implementer left behind. If the merge conflicts or a check fails, send the exact failure (the command and its output) to a fresh implementer for that ticket. After two failed attempts, treat the ticket as blocked.

6. For a blocked ticket, comment what was found on the ticket, leave it open, and carry on with every ticket that does not depend on it.

7. If a merge changes the **frontier** of available tickets, kick off **implementer subagents** for the new tickets.

8. Once every ticket is merged or blocked, run the check for each item in the spec's Done When list, if it has one. Then call the Skill tool with `code-review` on the integration branch. Send the failed Done When items and the review's findings to a single fresh **implementer subagent**. Then re-run the checks for what it fixed. This is one round: what is still open goes into your final report, with your reason for any finding you judged wrong, and no second review starts.

9. If a draft PR exists, rewrite its body (keeping the closing references), comment the code review's reports on it and mark it ready for review. Otherwise, resolve each merged ticket the way the issue tracker closes work, and report the integration branch. Either way, report which tickets are blocked and why, the result of each Done When check, and the findings left open.

10. Clean up all **implementer subagent** worktrees.
