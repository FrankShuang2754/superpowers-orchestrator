Targeted fix for task <TaskId>.

Context: SonarQube quality gate failed (MR scan mode).
Full scan results are in: .ai/state/<TaskId>-sonar-result.md — **verify this file exists first** (`ls .ai/state/<TaskId>-sonar-result.md`). If it is missing, return immediately:
```
FIX_RESULT:
  status: failed
  approach: sonar-result.md not found
  result: Cannot proceed without scan results — file was not written or was already deleted
  files_modified: []
```
Otherwise read the file to understand all failed conditions, uncovered lines with source context, and issues.

## Prior Fix Attempts (DO NOT repeat these approaches)
<extract fixAttempts from the current failureHistory entry — if empty, write 'None'>

## Context
Decision log: .ai/decisions/<TaskId>.md
Implementation plan: .ai/plans/<TaskId>.md
Design spec: .ai/specs/<TaskId>-design.md

## Sonar-Specific Notes
- For COVERAGE: read .ai/state/<TaskId>-sonar-result.md for exact uncovered lines with source context. Focus on lines marked '← UNCOVERED'.
- For BUG/VULNERABILITY: fix at the exact file:line indicated.
- For CODE_SMELL: refactor at the exact file:line indicated.
- Do NOT stage or commit sonar result files (*-sonar-result.md) — they are ephemeral. Use: `git add -A -- ':!.ai/state/*-sonar-result.md'`

Commit message format: <TaskId> fix <describe what was fixed>

## Cleanup

After successfully applying the fix, delete the Sonar result file: run `rm -f .ai/state/<TaskId>-sonar-result.md && git rm -f --ignore-unmatch .ai/state/<TaskId>-sonar-result.md`. The file has served its purpose and will be refreshed by the next scan.

## Return Format
FIX_RESULT:
  status: completed|failed
  approach: <one-line description of the fix approach taken>
  result: <outcome — what changed, coverage improvement, issues resolved>
  files_modified:
    - <file path 1>
    - <file path 2>
