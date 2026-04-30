# Stage 8: Sonar Quality Gate (MR Scan)

After the merge request is created in Stage 7, GitLab automatically triggers a Sonar MR scan via webhook. This stage waits for that scan to complete and checks the results.

**Dependency:** The `/ci-trigger` retry mechanism relies on GitLab CI being configured to trigger pipelines on **Note Events** (MR comments), not just Push Events. If your GitLab instance only triggers pipelines on push, the `/ci-trigger` fallback will not work and the auto-triggered pipeline must succeed on its own.

**Action:**

1. **Parse MR info** from state file:
   - Read `mergeRequestUrl` from state file (e.g., `http://gitlab.myhexin.com/10jqka/ifund/thsjj-jj-positionquery-web/merge_requests/831`)
   - Extract:
     - GitLab host: `http://gitlab.myhexin.com`
     - Project path: `10jqka/ifund/thsjj-jj-positionquery-web`
     - MR IID: `831`
   - URL-encode the project path for API calls (e.g., `10jqka%2Fifund%2Fthsjj-jj-positionquery-web`)

2. **Wait for Sonar scan pipeline** — locate the triggered run via CI/CD MCP:

   `cicd.sonarPipelineId` is already known from Stage 1 — use it directly. No need to parse CI robot comments.

   - Record `mergeTimestamp`
   - Initialize `triggerAttempt` = 0, maximum 5 trigger attempts

   **Poll loop** (repeat until run found or `triggerAttempt` ≥ 5):

   a. **Query pipeline history** via CI/CD MCP:
      ```
      mcp__cicd__pipelines_get_app_pipline_history_info(
        pipelineId=cicd.sonarPipelineId,
        startYmd=<today>,
        endYmd=<today>
      )
      ```
      - In the returned records, find the entry matching ALL of:
        - `pipeline_trigger_mod` = `"hook触发"` (auto-triggered by MR)
        - `pipeline_run_des` contains `"MR ID: <mrIid>"`
        - `pipeline_create_time` closest to and after `mergeTimestamp`
      - If found, extract its `pipeline_history_id`, reset `triggerAttempt` to 0, and exit the poll loop

   b. **If no matching run found after 30 seconds** (webhook may not have fired):
      - Increment `triggerAttempt`
      - If `triggerAttempt` ≥ 5 → stop and report:
        > "Sonar MR scan pipeline was not detected after 5 `/ci-trigger` attempts for <TaskId>. Please check webhook configuration manually."
        Preserve state for later resume.
      - Otherwise, post `/ci-trigger` comment on MR:
        ```
        POST <gitlabHost>/api/v4/projects/<urlEncodedProjectPath>/merge_requests/<mrIid>/notes
        Header: PRIVATE-TOKEN: <token from .ai/gitlab-token>
        Body: { "body": "/ci-trigger" }
        ```
        Report: > "Sonar pipeline not detected after 30 seconds. Posted `/ci-trigger` comment on MR (attempt <triggerAttempt>/5). Waiting for pipeline to start..."
      - Wait 15 seconds, loop back to step (a)

   **Poll the exact run** via `mcp__cicd__pipelines_get_run`:
   ```
   mcp__cicd__pipelines_get_run(pipeline_history_id=<extracted_id>)
   ```
   - Poll every 30 seconds, maximum 60 retries (30 minutes)
   - If `pipeline_run_status` is `succeeded` → reset `stageRetryCount["stage-8-build"]` to 0, then proceed to step 3
   - If `pipeline_run_status` is `failed` or error:
     1. **Analyze failure reason** from the run details/logs returned by `mcp__cicd__pipelines_get_run`
     2. **If build/compilation error detected** — use ALL of the following signals (not just English keywords):
        - Build/compile phase failed AND log contains any of: `BUILD FAILURE`, `COMPILATION ERROR`, `compile error`, `编译错误`, `build failed`, `cannot find symbol`, test output showing failures/errors
        - Distinguish from infrastructure failures: infrastructure issues show errors like `connection refused`, `timeout connecting`, `authentication failed`, with no build phase output
        If build error signals are present:
        - Report: > "Sonar pipeline failed due to a build error for <TaskId>. Attempting automatic fix."
        - Dispatch a fix subagent:
          ```
          Agent(
            subagent_type="general-purpose",
            description="<TaskId> build error fix",
            prompt=(read `skills/orchestrator/prompts/stage8-build-fixer.md`, substituting:
                    <TaskId> → actual task ID
                    <paste relevant log excerpt> → actual failure log from get_run)
          )
          ```
        - After fix subagent returns: record result in `failureHistory`, increment `stageRetryCount["stage-8-build"]` and `totalRetryCount`
        - Set `currentStage` → `stage-5-push`, remove `stage-5-push`, `stage-7-merge`, `stage-8-sonar` from `completedStages` (keep `stage-6-deploy`), reset `stageRetryCount["stage-5-push"]` to 0 and `stageRetryCount["stage-4-review"]` to 0, then re-run **Stage 5 → Stage 7 → Stage 8** (skip Stage 6)
        - Check `stageRetryCount["stage-8-build"]` — if ≥ 5, stop and escalate to user:
          > "Build error fix has failed 5 times for <TaskId>. Please investigate manually."
     3. **Otherwise** (environment, infrastructure, configuration, or unrecognizable error):
        - Re-enter the poll loop above via `/ci-trigger` (counts toward `triggerAttempt`)
        - If `triggerAttempt` ≥ 5 → stop and report:
          > "Sonar MR scan pipeline (pipelineId: <cicd.sonarPipelineId>, run: <pipeline_history_id>) failed for <TaskId> after 5 retries. Failure log: <summary>. Please investigate manually."
          Preserve state for later resume.

3. **Check Sonar scan results** — dispatch via **Agent tool** using the `superpowers:sonar-checker` agent. Initialize `sonarCheckRetry` = 0 (local counter, not persisted).

   **First attempt:** pass `skipAnalysisWait: true` since the CI/CD pipeline has just completed.
   ```
   Agent(
     subagent_type="superpowers:sonar-checker",
     description="<TaskId> sonar quality check",
     prompt="Stage 8 Sonar quality gate check for task <TaskId>.
            projectKey: <cicd.projectKey from state file>
            pullRequest: <mrIid>
            skipAnalysisWait: true (the CI/CD pipeline has already completed successfully — skip Step 1 analysis polling)

            Check the SonarQube quality gate status for this pull request and retrieve any unresolved issues.
            Write the full structured result to: .ai/state/<TaskId>-sonar-result.md
            Return a summary message (SONAR_RESULT: PASSED/FAILED with conditions summary and file path)."
   )
   ```

   **Retry attempts (if step 4 detects an error):** omit `skipAnalysisWait` so Step 1 polls SonarQube until analysis is complete.
   ```
   Agent(
     subagent_type="superpowers:sonar-checker",
     description="<TaskId> sonar quality check (retry <sonarCheckRetry>)",
     prompt="Stage 8 Sonar quality gate check for task <TaskId>.
            projectKey: <cicd.projectKey from state file>
            pullRequest: <mrIid>

            Check the SonarQube quality gate status for this pull request and retrieve any unresolved issues.
            Write the full structured result to: .ai/state/<TaskId>-sonar-result.md
            Return a summary message (SONAR_RESULT: PASSED/FAILED with conditions summary and file path)."
   )
   ```

4. **Handle Sonar results:**
   - If `SONAR_RESULT: PASSED` → run `rm -f .ai/state/<TaskId>-sonar-result.md && git rm -f --ignore-unmatch .ai/state/<TaskId>-sonar-result.md` (cleanup; also remove from git index if tracked), update state file, proceed to Stage 9
   - If `SONAR_RESULT: FAILED` → update state file (`currentStage` → `stage-8-sonar`, `stageStatus` → `verification_failed`, increment `stageRetryCount["stage-8-sonar"]` and `totalRetryCount`, record failure in `failureHistory` with sonar details), then dispatch a targeted fix subagent:
     ```
     Agent(
       subagent_type="superpowers:sonar-fixer",
       description="<TaskId> sonar fix",
       prompt=(read `skills/orchestrator/prompts/stage8-sonar-fixer.md`, substituting:
               <TaskId> → actual task ID
               <extract fixAttempts> → fixAttempts from current failureHistory entry, or "None")
     )
     ```
     After fix subagent returns, parse `FIX_RESULT` and append a new entry to `fixAttempts` in the current `failureHistory` record: `{ "attempt": <N>, "approach": <approach>, "result": <result>, "filesModified": <files_modified> }`. Save state file. The sonar-fixer has already cleaned up the sonar result file after a successful fix.
     **Verify no uncommitted changes**: run `git status` — if there are uncommitted changes, commit them with `<TaskId> fix address sonar issues` before proceeding.
     Set `currentStage` → `stage-5-push`, remove `stage-5-push`, `stage-7-merge`, `stage-8-sonar` from `completedStages` (keep `stage-6-deploy` — redeployment is not needed for sonar fixes), reset `stageRetryCount["stage-5-push"]` to 0 and `stageRetryCount["stage-4-review"]` to 0 (new round through Stage 5), then re-run **Stage 5 → Stage 7 → Stage 8** (skip Stage 6). The new push and re-merge will trigger a fresh MR scan automatically.

     Check `stageRetryCount["stage-8-sonar"]` — maximum 10 consecutive attempts. **Early warning:** if `stageRetryCount["stage-8-sonar"]` reaches 5, report:
     > "Sonar quality gate has failed 5 times for <TaskId>. Progress may be stalling — consider reviewing the remaining issues manually before continuing."
     If ≥ 10, stop and escalate to user:
     > "Sonar quality gate has failed 10 times for <TaskId>. Please review the issues manually and advise how to proceed."
     Reset `stageRetryCount["stage-8-sonar"]` to 0 when Sonar passes. Note: when re-running Stage 5 as part of a Sonar fix loop, Stage 5 verification pass should NOT reset `stageRetryCount["stage-8-sonar"]` — only a Sonar pass resets it. If `totalRetryCount` ≥ 60, stop and escalate to user:
     > "Task <TaskId> has accumulated 60 total retries across stages. This suggests a systemic issue. Please review and advise how to proceed."
   - **If neither PASSED nor FAILED (API error, project not found, analysis not yet available, or other unexpected response):**
     - Increment `sonarCheckRetry`
     - If `sonarCheckRetry` < 3: report:
       > "Sonar quality gate check returned an error for <TaskId> (attempt <sonarCheckRetry>/3): <error message>. Waiting 60 seconds before retrying (SonarQube may still be processing the analysis)."
       Wait 60 seconds, then re-dispatch sonar-checker using the **retry prompt** (without `skipAnalysisWait`) and loop back to step 4.
     - If `sonarCheckRetry` ≥ 3: escalate to user:
       > "Sonar quality gate check failed 3 times for <TaskId>. Last error: <error message>. Possible causes: SonarQube is unavailable, project key `<projectKey>` is incorrect, or the MR scan was not triggered. Please check SonarQube and advise: (1) Retry the check, (2) Skip Sonar and proceed to Stage 9, (3) Stop."
       - Option 1: reset `sonarCheckRetry` = 0, re-dispatch sonar-checker (retry prompt), loop back to step 4
       - Option 2: update state file noting Sonar was skipped, proceed to Stage 9 (use with caution)
       - Option 3: preserve state, stop workflow

**Output:** Sonar quality gate passed
**Transition:** Proceed to Stage 9
