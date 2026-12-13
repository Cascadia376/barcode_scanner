<!-- BEGIN shared engineering principles -->
# Engineering principles

Build the simplest reliable solution to the requested outcome. If a simpler approach would work, explain the trade-off and recommend it.

- Reuse what works. Remove obsolete code and duplication in scope. Leave unrelated refactors alone. Add abstractions, dependencies and settings only for a present need.
- Test observable outcomes. Extend existing tests for distinct failure modes. Consolidate duplicates when the same defects are still caught. Preserve regression and integrity checks. Avoid test-count or deletion quotas.
- Question rules that create manual work. Explain their cost and propose changes without silently changing business policy, security boundaries or release controls.
- Update existing guidance when behaviour changes. Replace stale instructions and omit temporary task history.
- Resolve recoverable blockers within your authority. Verify the result, report any gaps and bring genuine decisions back with a recommendation.
<!-- END shared engineering principles -->
