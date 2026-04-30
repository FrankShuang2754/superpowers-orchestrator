# Stage 4: AI Code Review

Before code is pushed to remote, dispatch the `code-reviewer` agent to review the full diff against the base branch. AI review catches architecture issues, code quality problems, and test gaps that per-task reviews during Phase 3c might miss — at the point when fixing is cheapest (before push).

**Prerequisite:** All three phases of Stage 3 (3a/3b/3c) are complete and confirmed.

**Action:**

0. **Check for uncommitted changes:** run `git status --porcelain`. If any uncommitted changes exist, warn user:
   > "Uncommitted changes detected on branch `<TaskId>`. These will NOT be included in the review diff. If Phase 3c left uncommitted work, please commit it now with `<TaskId> feat <description>` before proceeding."
   Wait for user to confirm before continuing.

1. **Determine the diff scope via commit messages:**
   - Read state file to get the base branch. Default: `master`
   - The dev branch is the current branch (same as `<TaskId>`)
   - Run `git merge-base <baseBranch> <TaskId>` to get the fork point
   - List all commits since fork point and classify them:
     ```bash
     # All commits on this branch
     git log --oneline --format="%h %s" <forkPoint>..HEAD

     # Commits matching this task (orchestrator enforces <TaskId> prefix)
     git log --oneline --format="%h %s" --grep="^<TaskId> " <forkPoint>..HEAD
     ```
   - **Compute the diff scope by commit message, not by branch boundary:**
     - If all commits have the `<TaskId>` prefix → review the full `git diff <forkPoint>..HEAD` (clean, no scope creep)
     - If some commits lack the `<TaskId>` prefix → report to user before reviewing:
       > "Found commits without `<TaskId>` prefix on this branch:
       > <list of non-TaskId commits>
       > These may be unrelated changes. How should I handle them?
       > (1) Exclude from review — only review `<TaskId>` commits
       > (2) Include anyway — review everything on the branch
       > (3) Stop and investigate"
       - Option 1: review only `git diff` of files changed in `<TaskId>`-prefixed commits
       - Option 2: review the full diff, reviewer will flag suspicious items
       - Option 3: stop workflow, preserve state

2. **Dispatch AI code review** via **Agent tool** using the `superpowers:code-reviewer` agent:

   The `diffScope` parameter passed to the reviewer depends on the user's choice in step 1:
   - **All commits are TaskId commits, or user chose Option 2 (include all):** `diffScope = "git diff <forkPoint>..HEAD"`
   - **User chose Option 1 (exclude non-TaskId commits):** compute the first TaskId commit via `git log --oneline --format="%h" --grep="^<TaskId> " <forkPoint>..HEAD | tail -1`. If this returns empty (no TaskId-prefixed commits found), report to user:
     > "No commits with `<TaskId>` prefix found on this branch. Did Phase 3c commit without the TaskId prefix? (1) Review the full diff anyway (treat as Option 2), (2) Stop and investigate."
     If user chooses (1), treat as Option 2 (full diff). Otherwise, `diffScope = "git diff <firstTaskIdCommit>~1..HEAD"`

   ```
   Agent(
     subagent_type="superpowers:code-reviewer",
     description="<TaskId> AI code review",
     prompt="Full AI code review for task <TaskId>.

            Task ID: <TaskId>
            Diff scope: `<diffScope>`

            ONLY review files changed within this diff scope. Ignore files outside it.

            Decision log: .ai/decisions/<TaskId>.md
            Design spec: .ai/specs/<TaskId>-design.md
            Implementation plan: .ai/plans/<TaskId>.md

            Review ALL changed files at the system level — not per-task correctness but:

            1. **Architecture integrity** — do all changes work together coherently? Are there integration issues between tasks?
            2. **Code quality** — error handling, naming conventions, adherence to project patterns
            3. **Testing quality** — edge cases covered? Assertions meaningful? Not just happy-path tests
            4. **Plan alignment** — does the implementation match the spec and plan? Are there deviations?

            Categorize issues as: Critical (must fix), Important (should fix), or Suggestion (nice to have).

            Return the complete review with all issues and categorizations."
   )
   ```

3. **Handle review results:**
   - Parse the review output for issues categorized as Critical or Important
   - **If no Critical/Important issues found:** proceed to Stage 5
     > "AI code review passed for `<TaskId>`. No issues found. Proceeding to Stage 5."
   - **If issues found:** present to user:
     > "AI code review found issues for `<TaskId>`:
     > <summary of issues>
     >
     > (1) Auto-fix — dispatch fix agent to address issues
     > (2) Skip and proceed — push anyway (issues logged to decision log)
     > (3) Stop and fix manually"
     - **Option 1** → proceed to step 4 (fix loop)
     - **Option 2** → log issues to decision log (`.ai/decisions/<TaskId>.md`), proceed to Stage 5
     - **Option 3** → stop workflow, preserve state for resume

4. **Fix loop:**
   - Update state file: set `currentStage` → `stage-4-review`, `stageStatus` → `verification_failed`, increment `stageRetryCount["stage-4-review"]` and `totalRetryCount`, record failure in `failureHistory` with the review issues summary. Save state file.
   - Dispatch fix subagent:
     ```
     Agent(
       subagent_type="superpowers:fixer",
       description="<TaskId> AI review fix",
       prompt=(read `skills/orchestrator/prompts/stage4-review-fixer.md`, substituting:
               <TaskId> → actual task ID
               <paste review issues> → formatted issues from code-reviewer output
               <extract fixAttempts> → fixAttempts from current failureHistory entry, or "None")
     )
     ```
   - After fix subagent returns, parse `FIX_RESULT` and append a new entry to `fixAttempts` in the current `failureHistory` record: `{ "attempt": <N>, "approach": <approach>, "result": <result>, "filesModified": <files_modified> }`. Save state file.
   - **Verify no uncommitted changes:** run `git status` — if there are uncommitted changes, commit them with `<TaskId> fix address AI review findings` before proceeding.
   - Re-run Stage 4 from step 1 (re-dispatch code-reviewer with the updated diff).
   - Maximum **6 consecutive review-fix cycles** for `stageRetryCount["stage-4-review"]`. If ≥ 6, stop and ask user:
     > "AI review has found issues 6 times for `<TaskId>` despite fixes. Please review the remaining issues manually. (1) Proceed to Stage 5 anyway, (2) Stop and investigate."
   - If `totalRetryCount` ≥ 60, stop and escalate to user:
     > "Task `<TaskId>` has accumulated 60 total retries across stages. This suggests a systemic issue. Please review and advise how to proceed."
   - Reset `stageRetryCount["stage-4-review"]` to 0 when review passes.

**Output:** AI code review passed and acknowledged
**Transition:** Proceed to Stage 5
