Targeted fix for task <TaskId>.

Context: Deployment of feature branch feature-<TaskId> failed. Here is the failure description from the user:
<paste the deployment failure symptoms provided by the user>

## Prior Fix Attempts (DO NOT repeat these approaches)
<extract fixAttempts from the current failureHistory entry — if empty, write 'None'>

## Context
Decision log: .ai/decisions/<TaskId>.md
Implementation plan: .ai/plans/<TaskId>.md
Design spec: .ai/specs/<TaskId>-design.md

Investigate the codebase for the likely cause of the deployment failure. Common causes:
- Missing or incorrect configuration (application.yml, pom.xml, etc.)
- Runtime errors not caught by unit tests (NPE, class not found, bean wiring failures)
- Environment-specific issues (database schema, external service URLs)

Commit message format: <TaskId> fix <describe what was fixed>

## Return Format
FIX_RESULT:
  status: completed|failed
  approach: <one-line description of the fix approach taken>
  result: <outcome — what changed, test results after fix>
  files_modified:
    - <file path 1>
    - <file path 2>
