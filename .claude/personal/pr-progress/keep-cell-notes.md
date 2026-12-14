Issue #261: keep the notes a person leaves on cells of the planning file.

Plan
- CellNote (line, week, text, author), MandateQuestion.CELL_NOTES, PlanningWorkbook writes comments
- Skill asks the author, proposing USERNAME (Windows) / USER (Linux)
- Note revisions stay on Prämissenänderungen: a replayed release asks for the notes too
- Verify the whole suite locally (CI over its limit), then commit, push, draft PR

Done
- Implementation, tests, skill rule, process doc; hooks pass

Next
- Finish the batched local suite run, compare failures against main
- Commit and draft PR once the user agrees
