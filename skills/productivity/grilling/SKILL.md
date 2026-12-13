---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, with your recommended answer to each. Then wait for the user's answers before the next round.

## Asking a round

Put every question to the user with the AskUserQuestion tool, so they answer by picking instead of typing a reply. One call takes up to four questions. A larger frontier goes out in several calls in a row, four at a time and most foundational first, and only then do you recompute the frontier.

Fill each question like this:

- **header**: the question's title, in 12 characters or fewer.
- **question**: the question itself, ending in "?". The user may see only the dialog while it is open, so the question carries what they need to decide: what the decision is about, and any fact you found that bears on it.
- **options**: two to four distinct answers, your recommended one first with " (Recommended)" at the end of its label. Each description says what choosing that answer means and what it costs. When a question has no natural set of answers, offer the likeliest ones: the user can always pick "Other" and type their own.
- **multiSelect**: true only when the answers can be combined, as in "which of these cases must it handle?".

An answer typed under "Other", or a note added to a choice, counts as fully as a picked option. Read it closely, since it often settles more of the tree than the question asked.

Where the AskUserQuestion tool is not available, ask the round as text instead: number and title each question, and give your recommended answer on its own line after it, with the question worded so "yes" accepts that answer.

## Moving the frontier

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Then ask the user, with the same tool, whether you have reached a shared understanding, and act on it only once they confirm.
