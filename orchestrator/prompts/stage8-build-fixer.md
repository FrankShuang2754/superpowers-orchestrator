Fix a build/compilation error blocking the Sonar MR scan pipeline for task <TaskId>.

Pipeline failure log:
<paste relevant log excerpt>

## Context
Decision log: .ai/decisions/<TaskId>.md
Implementation plan: .ai/plans/<TaskId>.md
Design spec: .ai/specs/<TaskId>-design.md

Fix the compilation/build error at the exact file and line indicated in the log.
Commit the fix with message: <TaskId> fix build error <brief description>

## Return Format
FIX_RESULT:
  status: completed|failed
  approach: <one-line description>
  result: <what was fixed>
  files_modified:
    - <file path>
