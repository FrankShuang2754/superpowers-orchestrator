# Stage 5: Push Code

**Action:**
1. Run full test suite via **Agent tool** using the `superpowers:verifier` agent:
   ```
   Agent(
     subagent_type="superpowers:verifier",
     description="<TaskId> verification",
     prompt="Stage 5 verification for task <TaskId>.
            Run the full test suite and verify all tests pass.
            If tests fail, return a detailed summary of failures.
            When done, return verification results (pass/fail, test counts, exit code)."
   )
   ```
   - If verification fails: update state file (keep `currentStage` as `stage-5-push`, `stageStatus` → `verification_failed`, increment `stageRetryCount["stage-5-push"]` and `totalRetryCount`, record failure in `failureHistory`), then dispatch a targeted fix subagent:
     ```
     Agent(
       subagent_type="superpowers:fixer",
       description="<TaskId> targeted fix",
       prompt=(read `skills/orchestrator/prompts/stage5-fixer.md`, substituting:
               <TaskId> → actual task ID
               <failure source> → "verification" or the failing component name
               <paste failure details> → actual failure output
               <extract fixAttempts> → fixAttempts from current failureHistory entry, or "None")
     )
     ```
     After fix subagent returns, parse `FIX_RESULT` and append a new entry to `fixAttempts` in the current `failureHistory` record: `{ "attempt": <N>, "approach": <approach>, "result": <result>, "filesModified": <files_modified> }`. Save state file.
     **Verify no uncommitted changes**: run `git status` — if there are uncommitted changes, commit them with `<TaskId> fix address verification failures` before re-running verification.
     **Before re-running**, check `stageRetryCount["stage-5-push"]` — maximum 6 consecutive attempts. If ≥ 6, stop and escalate to user (do NOT re-run):
     > "Verification has failed 6 times for <TaskId>. Please review the failures manually and advise how to proceed."
     Reset `stageRetryCount["stage-5-push"]` to 0 and `stageRetryCount["stage-4-review"]` to 0 when verification passes (a successful verification clears both review and push cycle counts). If `totalRetryCount` ≥ 60, stop and escalate to user:
     > "Task <TaskId> has accumulated 60 total retries across stages. This suggests a systemic issue. Please review and advise how to proceed."
2. Push dev branch to remote: `git push -u origin <TaskId>`
   - If push fails:
     - If error indicates "rejected" or "non-fast-forward" (remote branch has diverged): report:
       > "Push rejected for <TaskId> — remote branch has new commits that aren't in your local branch. You need to rebase first: `git pull --rebase origin <TaskId>`. Please resolve and confirm when ready."
     - Otherwise: report:
       > "Push failed for <TaskId>: <error message>. Please check network/permissions and confirm when ready to retry."
   - Retry push after user confirms. Do NOT re-run verification — code has already been verified.

**Output:** Code verified and pushed to remote
**Transition:** Proceed to Stage 6
