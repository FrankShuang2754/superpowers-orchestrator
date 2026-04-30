Targeted fix for task <TaskId>.

Context: AI code review found issues in the implementation. The following issues need to be addressed:
<paste review issues>

## Prior Fix Attempts (DO NOT repeat these approaches)
<extract fixAttempts from the current failureHistory entry — if empty, write 'None'>

## Context
Decision log: .ai/decisions/<TaskId>.md
Implementation plan: .ai/plans/<TaskId>.md
Design spec: .ai/specs/<TaskId>-design.md

Address ALL review issues listed above. For each issue:
- Read the relevant source code in context
- Make targeted fixes — do NOT re-implement working code
- If the issue involves behavioral changes, write or update tests
- Run the full test suite after fixing to verify nothing is broken
- If tests fail after your fix: return `status: failed` with the test failure details — do NOT return `status: completed` with failing tests

Commit message format: <TaskId> fix <describe what was fixed>

## Return Format
FIX_RESULT:
  status: completed|failed
  approach: <one-line description of the fix approach taken>
  result: <outcome — which issues were addressed, test results>
  files_modified:
    - <file path 1>
    - <file path 2>
