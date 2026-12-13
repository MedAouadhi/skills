---
"mattpocock-skills": minor
---

`grilling` now asks each round through the `AskUserQuestion` tool: every question is a dialog with two to four answers, the recommended one first and marked (Recommended), four questions per call. It also asks for the final confirmation of a shared understanding the same way. Where the tool is not available, it falls back to numbered text questions with the recommended answer on its own line. `grill-me` and `grill-with-docs` run `grilling`, so they change with it.
