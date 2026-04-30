Phase 3a for task <TaskId>.
Task description: <jiraDescription from state file>
User's original request context: <userRequest from state file, omit if empty>

## Prior Clarification History
<if clarificationHistory is non-empty in state file, list each entry as:
  - [type] paused at <pausedAt>: Q: <questions> → A: <answers>
  otherwise omit this section entirely>

Save the spec document to: .ai/specs/<TaskId>-design.md
Check if .ai/specs/<TaskId>-design.md already exists — if so, resume from existing content.

## Decision Log
Decision log path: .ai/decisions/<TaskId>.md
If the file already exists, read it first and append. If not, create it.
Before returning, append a section to the decision log:
```
## Phase 3a: Brainstorming (<date>)
### Adopted Approach
- <what was chosen and why>
### Rejected Alternatives
- <alternative>: <why rejected>
### User Preferences Expressed
- <any preferences the user stated during discussion>
### Open Questions
- <anything unresolved>
```
Commit the decision log together with the spec: git add .ai/specs/<TaskId>-design.md .ai/decisions/<TaskId>.md && git commit -m '<TaskId> docs add design spec and decision log'

Commit message format: <TaskId> <Type> <Message>

## Return Format
When done, return in this exact format:
PHASE_RESULT:
  status: completed|failed|abandoned
  summary: <one-line summary>
  key_decisions:
    - <decision 1>
    - <decision 2>
  risks_identified:
    - <risk 1>
  context_for_next_phase: <what the planner should pay special attention to>

If the user decides to abandon the task, return 'ABANDONED' and the reason.
