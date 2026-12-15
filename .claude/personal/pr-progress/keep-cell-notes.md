Issue #261: keep the notes a person leaves on cells of the planning file.

Plan
- CellNote (line, week, text, author), MandateQuestion.CELL_NOTES, PlanningWorkbook writes comments
- Skill asks the author, proposing USERNAME (Windows) / USER (Linux)
- Note revisions stay on Prämissenänderungen: a replayed release asks for the notes too
- Verify the whole suite locally (CI over its limit), then commit, push, draft PR

Done
- Implementation, tests, skill rule, process doc; hooks pass on fb216a9 (main)
- Committed 8e32dc3, draft PR #266 open
- Local CI green on 8e32dc3's tree: 1839 passed, 131 skipped; posted on the PR

Next
- Review by the user
