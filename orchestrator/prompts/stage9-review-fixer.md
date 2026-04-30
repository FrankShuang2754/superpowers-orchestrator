Targeted fix for task <TaskId>.

Context: Code review feedback on MR <mrIid>. The following review comments need to be addressed:
<paste the formatted review comments list>

## Prior Fix Attempts (DO NOT repeat these approaches)
<extract fixAttempts from the current failureHistory entry — if empty, write 'None'>

## Context
Decision log: .ai/decisions/<TaskId>.md
Implementation plan: .ai/plans/<TaskId>.md
Design spec: .ai/specs/<TaskId>-design.md

Address ALL review comments listed above. For each comment:
- Read the relevant source code in context
- Make the requested change
- If the comment involves behavioral changes, write or update tests

Commit message format: <TaskId> fix <describe what was fixed>

## Return Format
FIX_RESULT:
  status: completed|failed
  approach: <one-line description of the fix approach taken>
  result: <outcome — which comments were addressed, test results>
  files_modified:
    - <file path 1>
    - <file path 2>
