# Stage 6: Deploy to Test Environment

**Action:**
1. If `cicd.deployPipelineId` is null: ask user to provide the deployment pipeline ID, store it in state, then proceed
2. Dispatch via **Agent tool** using the `superpowers:deployer` agent:
   ```
   Agent(
     subagent_type="superpowers:deployer",
     description="<TaskId> deploy dev branch",
     prompt="Deploy dev branch to test environment for task <TaskId>.
            deployPipelineId: <cicd.deployPipelineId from state file>
            programName: <cicd.programName from state file>
            branch: <TaskId>
            taskId: <TaskId>"
   )
   ```
3. Handle `DEPLOY_RESULT` (track consecutive re-dispatch count in a local `deployRetry` counter, starting at 0):
   - `status: succeeded` → proceed to Stage 7
   - `status: failed` → report to user:
     > "Deployment pipeline failed for <TaskId>. (1) Retry pipeline, (2) Stop and investigate."
     - Option 1: increment `deployRetry`, re-dispatch the deployer subagent. If `deployRetry` ≥ 3, escalate instead:
       > "Deployment has failed 3 consecutive times for <TaskId>. Please investigate the pipeline manually and advise how to proceed."
       Stop, preserve state.
     - Option 2: stop workflow, preserve state
   - `status: timeout` → report to user:
     > "Deployment pipeline timed out after 15 minutes for <TaskId>. (1) Continue polling (extend wait), (2) Stop and check manually."
     - Option 1: increment `deployRetry`, re-dispatch the deployer subagent. If `deployRetry` ≥ 3, escalate:
       > "Deployment has timed out 3 consecutive times for <TaskId>. Please check the pipeline manually and confirm the outcome."
       Stop, preserve state.
     - Option 2: stop workflow, preserve state for later resume

**Output:** Dev branch deployed to test environment
**Transition:** Proceed to Stage 7
