<!-- BEGIN-PR-PROGRESS -->
## PR #229 — Carry the delivered payroll in the planning basis (closes #203)

**Plan**
- PlanningBasis.payroll, gathered by DemonstratedMandate.payroll() (latest received document stating one), handed on by the derivation phase and the weekly cycle.

**Done**
- Implemented with three tests; local runs of test_liquidity_planning_sources, test_payroll, test_structured_mandate, test_client_formats pass at d6ccad4. Draft PR opened, label bug.

**Next**
- Wait for CI and review; confirm the "latest payroll, not merged" choice with the reviewer.
<!-- END-PR-PROGRESS -->
