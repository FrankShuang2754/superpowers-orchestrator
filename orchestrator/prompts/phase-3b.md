Phase 3b for task <TaskId>.
Task description: <jiraDescription from state file>
Design spec location: .ai/specs/<TaskId>-design.md (read this first)

## Prior Clarification History
<if clarificationHistory is non-empty in state file, list each entry as:
  - [type] paused at <pausedAt>: Q: <questions> → A: <answers>
  otherwise omit this section entirely>

## Accumulated Context from Phase 3a
<extract from phaseContext['phase-3a'] in state file:>
Key decisions: <keyDecisions list>
Risks identified: <risksIdentified list>
Notes for planning: <contextForNextPhase>

## Decision Log
Decision log path: .ai/decisions/<TaskId>.md (read first, append before returning)
Append a section:
```
## Phase 3b: Planning (<date>)
### Plan Structure Decisions
- <task breakdown rationale, ordering decisions>
### Technical Risks & Mitigations
- <risk>: <mitigation planned>
### Dependencies & Assumptions
- <key assumptions made during planning>
```

Save the plan to: .ai/plans/<TaskId>.md
Check if .ai/plans/<TaskId>.md already exists — if so, resume from existing content.
Commit message format: <TaskId> <Type> <Message>
After plan is complete, commit: git add .ai/plans/<TaskId>.md .ai/decisions/<TaskId>.md && git commit -m '<TaskId> docs add implementation plan'

## Return Format
When done, return in this exact format:
PHASE_RESULT:
  status: completed|failed
  summary: <one-line summary>
  key_decisions:
    - <decision 1>
  risks_identified:
    - <risk 1>
  context_for_next_phase: <what the implementer should pay special attention to>
  task_count: <number of tasks in the plan>
