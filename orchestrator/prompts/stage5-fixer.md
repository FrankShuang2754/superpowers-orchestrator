Targeted fix for task <TaskId>.

Context: <failure source> failed. Here is the failure summary:
<paste failure details: verification errors, test env failures, or review feedback>

## Prior Fix Attempts (DO NOT repeat these approaches)
<extract fixAttempts from the current failureHistory entry — if empty, write 'None'>

## Context
Decision log: .ai/decisions/<TaskId>.md
Implementation plan: .ai/plans/<TaskId>.md
Design spec: .ai/specs/<TaskId>-design.md

Commit message format: <TaskId> fix <describe what was fixed>

## Return Format
FIX_RESULT:
  status: completed|failed
  approach: <one-line description of the fix approach taken>
  result: <outcome — what changed, test results after fix>
  files_modified:
    - <file path 1>
    - <file path 2>
