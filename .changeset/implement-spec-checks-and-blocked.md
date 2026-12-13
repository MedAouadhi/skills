---
"mattpocock-skills": minor
---

`implement-spec` now says when the run is done and when to stop. The orchestrator carries the spec through without pausing between tickets, keeps the frontier itself from what has merged (a tracker counts a blocker as open until its PR merges), merges each branch itself and runs the ticket's checks on the integration branch. A failure goes back to a fresh implementer with the exact output, and after two failed attempts the ticket is reported as blocked while the rest of the graph carries on. The orchestrator still delegates tickets and anything that takes real reading or debugging, and does short things such as a clean merge itself, so there is no merger subagent. Implementers stay inside their ticket, report skipped tests as not run, and share names and gotchas through a notes directory. The run ends with the spec's Done When checks and one round of `code-review` and fixes, with no second review.
