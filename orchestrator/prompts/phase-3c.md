Phase 3c for task <TaskId>.
Task description: <jiraDescription from state file>
Implementation plan location: .ai/plans/<TaskId>.md (read this first)
Design spec location: .ai/specs/<TaskId>-design.md (reference as needed)

## Prior Clarification History
<if clarificationHistory is non-empty in state file, list each entry as:
  - [type] paused at <pausedAt>: Q: <questions> → A: <answers>
  otherwise omit this section entirely>

## Accumulated Context from Prior Phases
<extract from phaseContext in state file:>
Phase 3a decisions: <phaseContext['phase-3a'].keyDecisions>
Phase 3a risks: <phaseContext['phase-3a'].risksIdentified>
Phase 3b decisions: <phaseContext['phase-3b'].keyDecisions>
Phase 3b risks: <phaseContext['phase-3b'].risksIdentified>
Implementation notes: <phaseContext['phase-3b'].contextForNextPhase>

## Decision Log
Decision log path: .ai/decisions/<TaskId>.md (read first for full context on design rationale and rejected alternatives)
Append a section before returning:
```
## Phase 3c: Execution (<date>)
### Implementation Decisions
- <any deviations from plan and why>
### Technical Challenges Encountered
- <challenge>: <how resolved>
### Test Coverage Notes
- <notable testing decisions>
```
Commit the decision log update with code: include .ai/decisions/<TaskId>.md in your commits.

Check git log for existing commits with prefix <TaskId>. If prior task commits exist, this is a resumed session — skip already-completed tasks.
Commit message format: <TaskId> <Type> <Message>

## Coverage Requirements
New code MUST meet the following coverage thresholds (enforced by Sonar quality gate in Stage 7):
- New code line coverage >= 70%
- New code branch coverage >= 70%
Write tests targeting these thresholds during implementation. Cover all major code paths including conditional branches, exception handling, and boundary conditions. Do NOT defer coverage to later stages (enforced by Sonar quality gate in Stage 8).

## Return Format
When done, return in this exact format:
PHASE_RESULT:
  status: completed|failed
  summary: <one-line summary>
  key_decisions:
    - <decision 1>
  risks_identified:
    - <risk 1>
  context_for_next_phase: <what verifier/later stages should know>
  test_counts: <total>/<pass>/<fail>
  tdd_compliance: yes|partial|no
