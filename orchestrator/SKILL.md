---
name: orchestrator
description: "Central workflow orchestrator. Only invoke when explicitly requested via /orchestrator command. Do NOT auto-invoke based on task context or JIRA mentions."
---

# Development Workflow Orchestrator

Central controller for the full development lifecycle. All stages are defined and driven from here. Individual skills are invoked as subagents — they do NOT chain to each other.

<HARD-GATE>
This skill controls stage transitions. Individual skills (brainstorming, writing-plans, etc.) MUST NOT invoke the next stage themselves. They complete their work and return control here.
</HARD-GATE>

<HARD-GATE>
## Subagent Dispatch Rule

When this orchestrator needs to invoke a skill (brainstorming, writing-plans, executing-plans, subagent-driven-development, verification-before-completion, deploy, sonar-scan, etc.), you MUST use the **Agent tool** to dispatch it as a subagent. You MUST NOT use the **Skill tool** to load skill content inline into the orchestrator's context.

**Why:** The orchestrator is a coordinator. Loading skill instructions into the orchestrator's context wastes context window, causes cross-stage interference, and breaks the subagent architecture.

**How to dispatch:**
```
Agent(
  subagent_type="superpowers:<role>",
  description="<TaskId> <phase name>",
  prompt=(read `skills/orchestrator/prompts/<prompt-file>.md`, substituting
          <TaskId> and other dynamic values from state file)
)
```
For short, self-contained prompts (e.g., verifier, deployer), inline prompt text is acceptable.

Each stage uses a dedicated agent type (e.g., `superpowers:brainstormer`, `superpowers:planner`, `superpowers:implementer`, `superpowers:verifier`, `superpowers:deployer`, `superpowers:sonar-checker`, `superpowers:fixer`, `superpowers:sonar-fixer`). The agent definition provides the role identity, skill invocation, tool restrictions, and model selection. The dispatch prompt provides only dynamic context (TaskId, file paths, task description).

The prompt MUST include:
- TaskId and task description
- Relevant file paths and artifacts from prior phases
- Phase-specific instructions (e.g., where to save output)
- Commit message format: `<TaskId> <Type> <Message>`

Do NOT use the Skill tool for any stage execution. No exceptions.

**Subagent failure handling:** If a dispatched subagent fails to return (timeout, crash, or error), do NOT silently proceed. Update state file with the failure, then report to user:
> "Subagent for <phase/stage> failed: <error if available>. (1) Retry the same phase, (2) Stop and investigate."
- Option 1: re-dispatch the same subagent
- Option 2: stop the workflow, preserve current state for later resume
</HARD-GATE>

## Prerequisites

### GitLab Private Token

The orchestrator requires a GitLab private token for MR comment polling and auto-merge (Stage 9). The token is stored in `.ai/gitlab-token` (one line, the token only). This file MUST NOT be committed to git — ensure it is listed in `.gitignore`.

**On every invocation** (including session resume), before proceeding to any stage:
1. Check if `.ai/gitlab-token` exists and is non-empty
2. If missing or empty, ask the user:
   > "A GitLab private token is required for automated code review and MR merge. Please provide your GitLab private token (with `api` scope)."
3. Write the token to `.ai/gitlab-token`
4. Ensure `.ai/gitlab-token` is in `.gitignore`: run `grep -qxF '.ai/gitlab-token' .gitignore 2>/dev/null || echo '.ai/gitlab-token' >> .gitignore`
5. Verify the token is NOT already tracked in git: `git ls-files --error-unmatch .ai/gitlab-token 2>/dev/null`. If it IS tracked, immediately run `git rm --cached .ai/gitlab-token` and commit: `git commit -m "<TaskId> chore remove gitlab token from git tracking"` — do this before any other work.

## Entry Point

When this skill is invoked, first determine the TaskId:

1. **User provided TaskId** (e.g., `FS-001`, `FW-002`) → Check prerequisites, then proceed to Stage 1 or resume from state file
2. **User provided a request but no TaskId** → Ask for TaskId before proceeding:
   > "This workflow requires a JIRA task ID. Please provide the task ID (e.g., FS-001)."
   
   After receiving TaskId, note the user's original request as context for Stage 3 (Development), check prerequisites, then proceed to Stage 1.

3. **Existing state file found** for the provided TaskId → Check prerequisites, then offer to resume (see Session Resume section)

**The orchestrator MUST have a TaskId before any stage can begin. No exceptions.**

**Concurrent execution guard:** After determining the TaskId and reading an existing state file, check `updatedAt`. If `stageStatus` is `in_progress` and `updatedAt` is within the last 5 minutes, warn:
> "State file for <TaskId> was updated less than 5 minutes ago — another orchestrator session may still be active. Running two sessions simultaneously will corrupt state. (1) Proceed anyway, (2) Stop."
Concurrent execution is not supported and will cause state corruption.

## Workflow Stages

```dot
digraph orchestrator {
    rankdir=TB;
    node [shape=box];

    "Stage 1: Acquire JIRA Task" -> "Stage 2: Create Dev Branch";
    "Stage 2: Create Dev Branch" -> "3a: Brainstorming";
    "3a: Brainstorming" -> "👤 Confirm Design" [label="completed"];
    "👤 Confirm Design" -> "3b: Writing Plans" [label="Y"];
    "👤 Confirm Design" -> "3a: Brainstorming" [label="N (revise)" style=dashed];
    "3b: Writing Plans" -> "👤 Confirm Plan" [label="completed"];
    "👤 Confirm Plan" -> "3c: Execution" [label="Y"];
    "👤 Confirm Plan" -> "3b: Writing Plans" [label="N (revise)" style=dashed];
    "3c: Execution" -> "Stage 4: AI Code Review";
    "Stage 4: AI Code Review" -> "Stage 5: Verify & Push Code";
    "Stage 5: Verify & Push Code" -> "Stage 6: Deploy to Test Env";
    "Stage 6: Deploy to Test Env" -> "Stage 7: Merge to Feature Branch (Create MR)";
    "Stage 7: Merge to Feature Branch (Create MR)" -> "Stage 8: Sonar Quality Gate (MR Scan)";
    "Stage 8: Sonar Quality Gate (MR Scan)" -> "Stage 9: Code Review + Auto-Merge";
    "Stage 9: Code Review + Auto-Merge" -> "Stage 10: Deploy Feature Branch";

    "Stage 8: Sonar Quality Gate (MR Scan)" -> "Stage 5: Verify & Push Code" [label="sonar fix\n(skip Stage 6)" style=dashed];
    "Stage 9: Code Review + Auto-Merge" -> "Stage 5: Verify & Push Code" [label="review fix\n(full re-run)" style=dashed];
    "Stage 10: Deploy Feature Branch" -> "Stage 5: Verify & Push Code" [label="code issue fix\n(full re-run)" style=dashed];
}
```

## State Management

All state is persisted to `.ai/state/<TaskId>-state.json` so work can resume after session interruption.

**Atomic state file writes:** Always write state updates to a temporary file first, then rename atomically:
1. Write new JSON to `.ai/state/<TaskId>-state.json.tmp`
2. Rename `.ai/state/<TaskId>-state.json.tmp` → `.ai/state/<TaskId>-state.json`

This prevents partial-write corruption if the process is interrupted. On session start, if a `.tmp` file exists alongside the main state file, delete it — it represents an incomplete write from a previous session.

**State file recovery:** If the state file exists but contains invalid JSON (parse error), check git history for the last valid version: `git log --oneline .ai/state/<TaskId>-state.json`. Offer to restore from the most recent commit:
> "State file for <TaskId> is corrupted. Found last valid version at commit <hash>. (1) Restore from git, (2) Start over from Stage 1."

**Current schema version:** `14`

For the complete state file structure, field definitions, and migration rules (v0→v13), see `skills/orchestrator/state-schema.md`. On session resume, read that file to apply the correct migration, then report to user: "State file for \<TaskId\> migrated from schema v\<old\> to v\<new\>."

**When updating the orchestrator:** If new fields are added to the state file, increment the schema version, add a migration rule to `skills/orchestrator/state-schema.md`, and update the "Current schema version" line above.

**On session start:** If `.ai/state/<TaskId>-state.json` exists, read it and resume from `currentStage` + `currentPhase`. For Stage 3, use `completedPhases` to determine which phase to resume from (e.g., if `phase-3a` and `phase-3b` are complete, resume from `phase-3c`).

**Artifact integrity check on resume:** Before resuming, verify that artifacts for completed phases still exist:
- If `phase-3a` in `completedPhases` → check `.ai/specs/<TaskId>-design.md` exists
- If `phase-3b` in `completedPhases` → check `.ai/plans/<TaskId>.md` exists
- Decision log `.ai/decisions/<TaskId>.md` is advisory — if missing, log a warning but do NOT roll back phases. It will be recreated by the next phase that runs.
- If a spec or plan artifact is missing: roll back `completedPhases` to remove that phase and all subsequent phases, then resume from the missing phase. Report to user:
  > "Artifact for <phase> is missing (.ai/specs/<TaskId>-design.md). Rolling back to re-run <phase>."

**On stage completion:** Update state file before transitioning:
- Add the completed stage to `completedStages` and set `currentStage` to the next stage's identifier (e.g., `stage-1-acquire`, `stage-2-branch`, `stage-3-development`, `stage-4-review`, `stage-5-push`, `stage-6-deploy`, `stage-7-merge`, `stage-8-sonar`, `stage-9-review`, `stage-10-deploy`)
- For Stage 3: update `completedPhases` only after the human confirmation gate passes (not after the subagent completes). This ensures that if the session is interrupted while waiting for user confirmation, the phase will be re-presented for confirmation on resume. Add `stage-3-development` to `completedStages` only after all three phases (3a, 3b, 3c) are complete.

## Stage Execution

At the start of each stage, use the Read tool to load the corresponding stage file. Execute that stage's instructions in full, then return here to update state and transition to the next stage. **Do not load stage files for stages you are not currently executing.**

| Stage | Identifier | File |
|-------|------------|------|
| Stage 1: Acquire JIRA Task | `stage-1-acquire` | `skills/orchestrator/stages/stage-1.md` |
| Stage 2: Create Dev Branch | `stage-2-branch` | `skills/orchestrator/stages/stage-2.md` |
| Stage 3: Development | `stage-3-development` | `skills/orchestrator/stages/stage-3.md` |
| Stage 4: AI Code Review | `stage-4-review` | `skills/orchestrator/stages/stage-4.md` |
| Stage 5: Verify & Push Code | `stage-5-push` | `skills/orchestrator/stages/stage-5.md` |
| Stage 6: Deploy to Test Env | `stage-6-deploy` | `skills/orchestrator/stages/stage-6.md` |
| Stage 7: Merge to Feature Branch | `stage-7-merge` | `skills/orchestrator/stages/stage-7.md` |
| Stage 8: Sonar Quality Gate | `stage-8-sonar` | `skills/orchestrator/stages/stage-8.md` |
| Stage 9: Code Review + Auto-Merge | `stage-9-review` | `skills/orchestrator/stages/stage-9.md` |
| Stage 10: Deploy Feature Branch | `stage-10-deploy` | `skills/orchestrator/stages/stage-10.md` |

---

## Pending Clarification

If at any stage the user (or a subagent) identifies that the requirement is unclear or incomplete and needs external input (e.g., from product owner, BA, or stakeholders), the orchestrator supports a formal clarification pause.

**Triggering:** The user says they need to clarify requirements, or a subagent reports that requirements are ambiguous and cannot proceed.

**Action:**

1. **Categorize the clarification type** — ask the user to classify what kind of clarification is needed:
   > "What type of clarification is needed?
   > (1) Supplemental — additional details, doesn't change existing understanding
   > (2) Corrective — current direction or approach is wrong, needs rethinking
   > (3) Scope change — requirements have changed (added/removed/modified)"

   This type drives the recovery strategy on resume. If a supplemental clarification later turns out to invalidate earlier work, the user can override during resume.

2. **Collect the questions** — ask user how they'd like to provide clarification:
   > "What needs to be clarified? (1) Type your questions in chat, (2) Provide a clarification document (file path)."
   - Option 1: ask user to type the open questions, record in state file
   - Option 2: ask user for the file path (absolute or relative to project root). Read the file, save a copy to `.ai/specs/<TaskId>-clarification.md`, and record both the file path and content summary in the state file's `pendingClarification`

3. **Update state file:**
   - `stageStatus` → `pending_clarification`
   - `totalClarifications` → `totalClarifications + 1`
   - `pendingClarification` → `{ "type": "<supplemental|corrective|scope_change>", "questions": ["<open questions>"], "pausedAt": "<currentStage>", "pausedPhase": "<currentPhase if in Stage 3>", "timestamp": "<now>" }`

4. **Commit state file:** `git add .ai/state/<TaskId>-state.json && git commit -m "<TaskId> chore pause for requirement clarification"`

5. **Report:**
   > "Task <TaskId> paused at <stage/phase> pending <type> clarification.
   > Open questions recorded. Resume with `/orchestrator <TaskId>` when clarification is available."

---

### Resuming from Clarification

**1. Detect clarification pause.** On resume, detect `stageStatus` = `pending_clarification`. Show the recorded open questions to the user.

**2. Collect answers.** Ask user for the clarification answers (supporting both chat and file input):
   > "The following questions were pending:
   > <list questions>
   > Please provide the answers or updated requirements. You can (1) Type in chat, or (2) Provide a clarification document (file path)."
   - Option 1: user types answers in chat → capture as text
   - Option 2: user provides a file path → read the file, save a copy to `.ai/specs/<TaskId>-clarification.md`, use the content as answers

**3. Build the clarification record.** After user provides answers, assemble:
   ```json
   {
     "type": "<from pendingClarification.type>",
     "pausedAt": "<from pendingClarification.pausedAt>",
     "pausedPhase": "<from pendingClarification.pausedPhase>",
     "questions": ["<from pendingClarification.questions>"],
     "answers": ["<user's answers>"],
     "rollbackAction": "<determined below>",
     "timestamp": "<now>"
   }
   ```

**4. Determine recovery strategy.** Use the clarification `type` to select the recovery path:

   > **Type: Supplemental**
   > - **Rollback:** `none` — no rollback. Resume from `pausedAt` stage/phase directly.
   > - If the user indicates the supplemental info actually changes earlier assumptions, ask them to re-classify as corrective or scope change and follow the corresponding path below.

   > **Type: Corrective**
   > - If paused during **Phase 3a or 3b**: resume that phase with updated context.
   > - If paused during **Phase 3c** (execution not yet complete): assess impact depth:
   >   - Architecture/design assumptions changed → roll back `completedPhases` to remove `phase-3a` and all subsequent, re-run from Phase 3a. `rollbackAction` → `"rollback-to-3a"`
   >   - Implementation details only → roll back `completedPhases` to remove `phase-3b` and `phase-3c`, keep `phase-3a`, re-run from Phase 3b. `rollbackAction` → `"rollback-to-3b"`
   >   - Minor, only affects remaining work → resume Phase 3c directly. `rollbackAction` → `"none"`
   >   - Uncertain → ask user:
   >     > "Which approach? (1) Resume execution with updated context, (2) Re-plan from Phase 3b, (3) Redesign from Phase 3a"
   > - If paused at **Stage 5+**: see "Stage 5+ structured recovery" below.

   > **Type: Scope Change**
   > - **Default:** roll back to Phase 3a — design must be re-evaluated. `rollbackAction` → `"rollback-to-3a"`
   > - If user confirms the scope change is minor: treat as supplemental (no rollback) or corrective (shallower rollback) based on their choice.

   > **Legacy migration:** If `pendingClarification.type` is empty (migrated from schema v11 or earlier): ask the user to categorize before proceeding, using the same three-type prompt from step 1 of the trigger flow.

**5. Stage 5+ structured recovery.** If clarification invalidates already-pushed or deployed code:
   > "The clarification affects already-pushed code. How would you like to proceed?
   > (1) Continue from current stage — push follow-up fixes later
   > (2) Roll back to Stage 3b — re-plan implementation, discard pushed changes
   > (3) Roll back to Stage 3a — redesign from scratch, discard pushed changes
   > (4) Abandon task"

   Map choices to state changes:
   - **(1)** → `rollbackAction` → `"none"`, resume from paused stage, no `completedStages` changes
   - **(2)** → `rollbackAction` → `"rollback-to-3b"`, clear `completedStages` entries after `stage-3-development`, set `currentStage` → `stage-3-development`, roll back `completedPhases` to remove `phase-3b` and `phase-3c`
   - **(3)** → `rollbackAction` → `"rollback-to-3a"`, clear `completedStages` after `stage-2-branch`, set `currentStage` → `stage-3-development`, clear all `completedPhases`
   - **(4)** → initiate task cancellation (see Task Cancellation section)

**6. Anti-loop detection.** Before applying the rollback, check for repeated clarification cycles:

   Read the last entry from `clarificationHistory` (if any):
   - If the last entry has the same `pausedAt` **AND** a non-`none` `rollbackAction` → **increment** `consecutiveRollbacks` by 1
   - Otherwise → **reset** `consecutiveRollbacks` to 0

   If `consecutiveRollbacks >= 3`:
   > "This task has gone through <N> consecutive clarification rollbacks at the same stage.
   > Please consider finalizing requirements before continuing:
   > (1) Pause task — confirm requirements externally, then resume
   > (2) Continue anyway — proceed with the determined recovery path
   > (3) Abandon task"
   - **(1)** → keep `stageStatus` as `pending_clarification`, update the pause message, stop workflow
   - **(2)** → proceed with recovery
   - **(3)** → initiate task cancellation

**7. Apply state changes and resume.**
   - If rollback specified: update `completedStages`, `completedPhases`, `currentStage`, and `currentPhase` accordingly
   - Append the clarification record to `clarificationHistory`
   - Set `stageStatus` → `in_progress`, `pendingClarification` → `null`
   - Commit state file:
     ```
     git add .ai/state/<TaskId>-state.json && git commit -m "<TaskId> chore resume after <type> clarification (<rollbackAction>)"
     ```
   - Resume from the determined stage/phase. The subagent prompt will include both the original `jiraDescription` and all entries from `clarificationHistory` for full context.

---

## Task Cancellation

If the user requests to cancel or abort the task at any point:

1. Ask user for cancellation level:
   > "How would you like to cancel task <TaskId>?
   > (1) Pause — preserve everything, can resume later
   > (2) Clean up — delete state file and .ai artifacts, keep the branch
   > (3) Full cleanup — delete state file, .ai artifacts, local branch, and remote branch"

2. **Option 1 (Pause):** update state file (`stageStatus` → `cancelled`), stop the workflow. Branch and all work remain intact for later resume.

3. **Option 2 (Clean up):** delete `.ai/state/<TaskId>-state.json`, `.ai/specs/<TaskId>-design.md`, `.ai/plans/<TaskId>.md`, `.ai/decisions/<TaskId>.md`, then stop. Branch and code commits remain.

4. **Option 3 (Full cleanup):** confirm again before proceeding (destructive action):
   > "This will permanently delete branch `<TaskId>` locally and on remote — including any uncommitted or unpushed changes. Are you sure? (yes/no)"
   If confirmed:
   - Stash any uncommitted changes: `git stash --include-untracked`
   - Switch to base branch: `git checkout master` (or user-specified base branch)
   - Delete local branch (force, discards unmerged work): `git branch -D <TaskId>`
   - Delete remote branch: `git push origin --delete <TaskId>`
   - Delete state and artifact files (if on another branch or worktree)
   - Report: "Task <TaskId> fully cleaned up."

---

## Session Resume

When user provides a task ID that already has a state file:

**If task is completed (all stages done):**
```
Task <TaskId> is already completed. Feature branch `feature-<TaskId>` has been deployed.
What would you like to do? (1) Start a new task with a different TaskId, (2) Nothing
```
Do NOT offer to re-run a completed workflow.

**If task is pending clarification:**
```
Task <TaskId> is paused at <stage/phase> pending requirement clarification.
Open questions:
<list questions from pendingClarification.questions>

Please provide the answers or updated requirements.
```
After user provides answers, follow the "Resuming from clarification" process in the Pending Clarification section.

**If task is cancelled or abandoned:**
```
Task <TaskId> was previously <cancelled/abandoned>.
What would you like to do? (1) Resume from <last active stage/phase>, (2) Start over from Stage 1, (3) Nothing
```
If option 2: reset state file (`completedStages` → [], `completedPhases` → [], `stageRetryCount` → `{ "stage-4-review": 0, "stage-5-push": 0, "stage-8-build": 0, "stage-8-sonar": 0 }`, `totalRetryCount` → 0, `failureHistory` → [], `totalClarifications` → 0, `consecutiveRollbacks` → 0, `clarificationHistory` → [], `stageStatus` → `in_progress`), then proceed from Stage 1.

**If task has verification failure (`verification_failed`):**
```
Found existing state for <TaskId>.
Current stage: <stage name>
Status: verification failed
Stage retry count: <stageRetryCount for current stage> / <max for this stage: 6 for stage-4-review, 6 for stage-5-push, 5 for stage-8-build, 10 for stage-8-sonar>
Total retry count: <totalRetryCount> / 60
Last failure: <reason and timestamp>

Resume verification for <TaskId>? (Y/N)
```
If user confirms:
- If `currentStage` is `stage-5-push`: re-run Stage 5 from step 1 (verification). The previous fix may have already been applied — verification will determine if it passes now. Re-run subsequent stages based on which stages are missing from `completedStages`.
- If `currentStage` is `stage-8-sonar`: re-run from Stage 5 (verify + push + re-merge + wait for MR scan). The sonar fix may have already been applied. Skip Stage 6 (deploy) if `stage-6-deploy` is still in `completedStages`.

**If task is in progress:**
```
Found existing state for <TaskId>.
Current stage: <stage name> (<status>)
Current phase: <phase name, if in Stage 3>
Completed stages: <list>
Completed phases: <list, if any>
Last failure: <reason and timestamp, if any>

Resume from <current stage/phase>? (Y/N)
```

If user confirms, resume from the persisted stage and phase. For Stage 3, skip already-completed phases (e.g., if `phase-3a` and `phase-3b` are in `completedPhases`, resume directly from `phase-3c`).

If not, ask what they'd like to do.

## Document Paths

All AI-generated documents use the `.ai` directory with TaskId naming:

| Document | Path |
|----------|------|
| Design spec | `.ai/specs/<TaskId>-design.md` |
| Implementation plan | `.ai/plans/<TaskId>.md` |
| Original requirements (if user-provided file) | `.ai/specs/<TaskId>-original-requirements.md` |
| Clarification document (if file provided) | `.ai/specs/<TaskId>-clarification.md` |
| Decision log | `.ai/decisions/<TaskId>.md` |
| State file | `.ai/state/<TaskId>-state.json` |
| GitLab token | `.ai/gitlab-token` (NOT committed to git) |

## Commit Message Format

All commits throughout the workflow MUST follow: `<TaskId> <Type> <Message>`

Example: `FS-001 feat add user login page`

See `superpowers:git-commit-style` for full specification. The orchestrator provides TaskId to all skills, ensuring every commit is traceable to the JIRA task.

## Red Flags

**Never:**
- Let individual skills invoke the next stage (this skill controls all transitions)
- Skip Phase 3a/3b/3c, even for "simple" or "one-line" changes — every task goes through brainstorming → planning → execution
- Edit code directly without first completing brainstorming (3a) and planning (3b) phases
- Push code without running verification
- Skip Sonar quality gate check after merge request
- Auto-merge an MR without detecting `/approve` from a reviewer
- Proceed without JIRA task ID
- Create branches with wrong naming conventions
- Lose state between sessions
- Commit the GitLab private token (`.ai/gitlab-token`) to git

**Always:**
- Persist state after every stage transition
- Use TaskId consistently in all branch names and file paths
- Wait for Sonar MR scan pipeline (auto-triggered by GitLab) to complete before checking results
- Wait for `/approve` comment in MR before auto-merging
- Verify MR state before attempting merge (may already be merged manually)
- Report current stage clearly to user
