# Stage 10: Deploy Feature Branch

**Action:**
1. Dispatch via **Agent tool** using the `superpowers:deployer` agent:
   ```
   Agent(
     subagent_type="superpowers:deployer",
     description="<TaskId> deploy feature branch",
     prompt="Deploy feature branch to test environment for task <TaskId>.
            deployPipelineId: <cicd.deployPipelineId from state file>
            programName: <cicd.programName from state file>
            branch: feature-<TaskId>
            taskId: <TaskId>"
   )
   ```
   Note: deploy the **feature branch** `feature-<TaskId>`, not the dev branch
2. Handle `DEPLOY_RESULT` (track consecutive re-dispatch count in a local `deployRetry` counter, starting at 0):
   - `status: succeeded` → proceed to completion
   - `status: timeout` → report to user:
     > "Deployment pipeline timed out after 15 minutes for <TaskId>. (1) Continue polling (extend wait), (2) Stop and check manually."
     - Option 1: increment `deployRetry`, re-dispatch the deployer subagent. If `deployRetry` ≥ 3, escalate:
       > "Deployment has timed out 3 consecutive times for <TaskId>. Please check the pipeline manually and confirm the outcome."
       Stop, preserve state.
     - Option 2: stop workflow, preserve state for later resume
   - `status: failed` → ask user for failure details first:
     > "Feature branch deployment failed for <TaskId>. Please provide: (1) Paste error logs or stack trace, (2) Describe the failure symptoms."
     After user provides details, attempt to auto-classify:
     - Logs contain compilation/build errors → Code issue (inform user of classification)
     - Logs contain infrastructure errors (connection refused, timeout, authentication) → Platform issue (inform user of classification)
     - Unclear → ask user: "(1) Code issue — I'll fix and re-push, (2) CI/CD platform issue — retry after it's resolved."
     - **Code issue:** Update state file: set `currentStage` → `stage-5-push`, `stageStatus` → `verification_failed`, increment `totalRetryCount`, record failure in `failureHistory` with the deployment error details, remove `stage-5-push`, `stage-6-deploy`, `stage-7-merge`, `stage-8-sonar`, `stage-9-review` from `completedStages`, reset `stageRetryCount["stage-5-push"]` to 0 and `stageRetryCount["stage-8-sonar"]` to 0 (new fix round). **Save state file before dispatching fix subagent** (crash-safe). Then dispatch:
       ```
       Agent(
         subagent_type="superpowers:fixer",
         description="<TaskId> deploy fix",
         prompt=(read `skills/orchestrator/prompts/stage10-deploy-fixer.md`, substituting:
                 <TaskId> → actual task ID
                 <paste the deployment failure symptoms provided by the user> → failure description from user
                 <extract fixAttempts> → fixAttempts from current failureHistory entry, or "None")
       )
       ```
       After fix subagent returns, parse `FIX_RESULT` and append a new entry to `fixAttempts` in the current `failureHistory` record. Save state file. **Verify no uncommitted changes**: run `git status` — if there are uncommitted changes, commit them with `<TaskId> fix address deployment failure` before proceeding. After fixes, re-run Stage 5 → Stage 6 → Stage 7 → Stage 8 → Stage 9 → retry Stage 10. If `totalRetryCount` ≥ 60, stop and escalate to user.
     - **Platform issue:** wait for user to confirm resolved, then retry Stage 10 directly

**Output:** Feature branch deployed to test environment
**Completion:** Update state file (`stageStatus` → `completed`, add `stage-10-deploy` to `completedStages`), report:
> "Workflow complete for <TaskId>. Feature branch `feature-<TaskId>` deployed to test environment.
>
> Post-deployment checklist (verify manually):
> - Service is accessible and responding
> - No startup errors in application logs
> - Key features from the JIRA task are working as expected"
