# Stage 3: Development (Agent-Driven)

<HARD-GATE>
ALL three phases (3a → 3b → 3c) are MANDATORY for every task, regardless of perceived complexity.
A one-line change still requires a spec and a plan. Do NOT skip any phase.
Do NOT directly edit code without completing Phase 3a and 3b first. No exceptions.
</HARD-GATE>

This stage follows a 3-phase process internally:

## Phase 3a: Brainstorming

- Dispatch via **Agent tool** using the `superpowers:brainstormer` agent (NOT Skill tool):
  ```
  Agent(
    subagent_type="superpowers:brainstormer",
    description="<TaskId> brainstorming",
    prompt=(read `skills/orchestrator/prompts/phase-3a.md`, substituting:
            <TaskId> → actual task ID
            <jiraDescription from state file> → jiraDescription field
            <userRequest from state file, omit if empty> → userRequest field)
  )
  ```
- **Important:** brainstorming skill will NOT invoke writing-plans. Control returns here.
- If subagent returns ABANDONED: delete any partially written spec file (`rm -f .ai/specs/<TaskId>-design.md`), update state file (`stageStatus` → `abandoned`), report to user, and stop the workflow.
- After subagent completes: parse `PHASE_RESULT` from the return. If `status` is `failed`, report to user:
  > "Phase 3a (Brainstorming) returned a failure status for <TaskId>. Summary: <summary>. (1) Retry brainstorming, (2) Stop and investigate."
  Extract `key_decisions`, `risks_identified`, and `context_for_next_phase` into `phaseContext["phase-3a"]` in the state file — if any field is missing or null, substitute `[]` for list fields and `""` for string fields (never store null). Update `artifacts.decisionsPath` to `.ai/decisions/<TaskId>.md`. Commit state: `git add .ai/state/<TaskId>-state.json && git commit -m "<TaskId> chore update state after brainstorming"`

- **Human confirmation gate** — present the brainstorming result and ask user to confirm before proceeding:
  > "Phase 3a (Brainstorming) completed for <TaskId>.
  > Design spec: `.ai/specs/<TaskId>-design.md`
  > Key decisions: <keyDecisions from phaseContext>
  > Risks identified: <risksIdentified from phaseContext>
  > Notes for planning: <contextForNextPhase from phaseContext>
  >
  > Please review the design spec. Proceed to planning? (Y) Yes, (N) Revise design"
  - **Y**: add `phase-3a` to `completedPhases`, commit state, then proceed to Phase 3b
  - **N**: ask user for feedback on what to change, then clear `phaseContext["phase-3a"]`, delete the existing spec file so brainstormer starts fresh, and re-run Phase 3a with the feedback appended to the subagent prompt. After re-run, present this confirmation gate again.

## Phase 3b: Writing Plans

- Dispatch via **Agent tool** using the `superpowers:planner` agent (NOT Skill tool):
  ```
  Agent(
    subagent_type="superpowers:planner",
    description="<TaskId> writing plans",
    prompt=(read `skills/orchestrator/prompts/phase-3b.md`, substituting:
            <TaskId> → actual task ID
            <jiraDescription from state file> → jiraDescription field
            <phaseContext['phase-3a'] fields> → keyDecisions, risksIdentified, contextForNextPhase from state file)
  )
  ```
- **Important:** writing-plans skill will NOT invoke execution. Control returns here.
- After subagent completes: parse `PHASE_RESULT` from the return. If `status` is `failed`, report to user:
  > "Phase 3b (Planning) returned a failure status for <TaskId>. Summary: <summary>. (1) Retry planning, (2) Stop and investigate."
  Extract `key_decisions`, `risks_identified`, and `context_for_next_phase` into `phaseContext["phase-3b"]` in the state file — if any field is missing or null, substitute `[]` for list fields and `""` for string fields. Commit state: `git add .ai/state/<TaskId>-state.json && git commit -m "<TaskId> chore update state after planning"`

- **Human confirmation gate** — present the plan summary and ask user to confirm before proceeding:
  > "Phase 3b (Planning) completed for <TaskId>.
  > Implementation plan: `.ai/plans/<TaskId>.md`
  > Task count: <task_count from PHASE_RESULT>
  > Key decisions: <keyDecisions from phaseContext>
  > Risks identified: <risksIdentified from phaseContext>
  > Notes for execution: <contextForNextPhase from phaseContext>
  >
  > Please review the implementation plan. Proceed to execution? (Y) Yes, (N) Revise plan"
  - **Y**: add `phase-3b` to `completedPhases`, commit state, then proceed to Phase 3c
  - **N**: ask user for feedback on what to change, then clear `phaseContext["phase-3b"]`, delete the existing plan file so planner starts fresh, and re-run Phase 3b with the feedback appended to the subagent prompt. After re-run, present this confirmation gate again.

## Phase 3c: Execution

- Dispatch via **Agent tool** using the `superpowers:implementer` agent (NOT Skill tool):
  ```
  Agent(
    subagent_type="superpowers:implementer",
    description="<TaskId> execution",
    prompt=(read `skills/orchestrator/prompts/phase-3c.md`, substituting:
            <TaskId> → actual task ID
            <jiraDescription from state file> → jiraDescription field
            <phaseContext fields> → all keyDecisions, risksIdentified, contextForNextPhase from phase-3a and phase-3b in state file)
  )
  ```
- **Important:** execution skill will NOT invoke finishing. Control returns here.
- Note: The execution skill commits code after each task internally. The orchestrator only needs to update the state file here.
- After subagent completes: parse `PHASE_RESULT` from the return. If `status` is `failed`, report to user:
  > "Phase 3c (Execution) returned a failure status for <TaskId>. Summary: <summary>. (1) Retry execution (subagent will skip already-completed tasks), (2) Continue to Stage 4 anyway — issues may be caught in code review, (3) Stop and investigate."
  Extract `key_decisions`, `risks_identified`, and `context_for_next_phase` into `phaseContext["phase-3c"]` in the state file — if any field is missing or null, substitute `[]` for list fields and `""` for string fields. Commit state: `git add .ai/state/<TaskId>-state.json && git commit -m "<TaskId> chore update task state after execution"`

**Output:** Code implemented, tested, committed locally
**Transition:** Proceed to Stage 4 (AI Code Review)
