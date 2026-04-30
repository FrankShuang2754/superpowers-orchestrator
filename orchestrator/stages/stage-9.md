# Stage 9: Code Review + Auto-Merge

This stage monitors the MR for code review approval and auto-merges after approval is detected.

**Action:**

1. **Read MR info and GitLab token:**
   - Read `mergeRequestUrl` from state file, extract GitLab host, project path (URL-encoded), and MR IID (same parsing as Stage 8 step 1)
   - Read GitLab private token from `.ai/gitlab-token`

2. **Wait for code review approval** — poll MR comments via GitLab API:
   - Report:
     > "Sonar quality gate passed for <TaskId>. Waiting for code review approval (`/approve` comment) on MR: <mergeRequestUrl>"
   - Poll MR notes via GitLab API:
     ```
     GET <gitlabHost>/api/v4/projects/<urlEncodedProjectPath>/merge_requests/<mrIid>/notes?sort=desc&per_page=100
     Header: PRIVATE-TOKEN: <token from .ai/gitlab-token>
     ```
   - **API error handling:** if the request returns a non-2xx status or a network error, retry up to 3 times with a 10-second backoff. If all 3 retries fail: report to user:
     > "GitLab API error while polling MR <mrIid> for <TaskId>: <status/error>. Please check network connectivity and token validity (`api` scope required), then confirm to resume polling."
     Wait for user confirmation before resuming the poll loop.
   - In the returned notes, apply the following logic for each note (skip system notes where `system: true`, skip notes from the MR author):
     - Body contains `/approve` (case-insensitive) → approval detected, exit poll loop
     - Body contains specific change requests (phrases like "should use", "please fix", "change X to Y", "wrong", "incorrect", "rename", "missing") → treat as actionable review feedback
     - General positive comments ("LGTM", "looks good", "nice work", "👍") or questions without change requests → NOT actionable, continue polling
   - Poll every 60 seconds, no hard timeout (code review may take time)
   - Every 10 minutes, report status:
     > "Still waiting for `/approve` on MR <mrIid> for <TaskId>. <N> comments found so far, none contain `/approve`."
   - If actionable review feedback detected: report to user:
     > "Review feedback detected on MR <mrIid>. Would you like me to address the feedback? (Y/N)"
     - If Y: collect the review comments — extract each note's `author.name` and `body` from the `/notes` API response, filter out system notes and bot comments, format as a numbered list:
         ```
         1. [reviewer_name] file.java:42 — "variable naming is confusing, rename to clarify intent"
         2. [reviewer_name] — "error handling in PaymentService.process() should catch specific exceptions, not Exception"
         ```
       Update state file: set `currentStage` → `stage-5-push`, `stageStatus` → `verification_failed`, increment `totalRetryCount`, record failure in `failureHistory` with review details, remove `stage-5-push`, `stage-6-deploy`, `stage-7-merge`, `stage-8-sonar` from `completedStages`, reset `stageRetryCount["stage-5-push"]` to 0 and `stageRetryCount["stage-8-sonar"]` to 0 (new fix round, not a continuation of previous failures). **Save state file before dispatching fix subagent** (crash-safe). Then dispatch:
       ```
       Agent(
         subagent_type="superpowers:fixer",
         description="<TaskId> review fix",
         prompt=(read `skills/orchestrator/prompts/stage9-review-fixer.md`, substituting:
                 <TaskId> → actual task ID
                 <mrIid> → MR IID from state file
                 <paste the formatted review comments list> → formatted review comments extracted above
                 <extract fixAttempts> → fixAttempts from current failureHistory entry, or "None")
       )
       ```
       After fix subagent returns, parse `FIX_RESULT` and append a new entry to `fixAttempts` in the current `failureHistory` record. Save state file. **Verify no uncommitted changes**: run `git status` — if there are uncommitted changes, commit them with `<TaskId> fix address review feedback` before proceeding. After fixes, re-run Stage 5 → Stage 7 → Stage 8 → retry Stage 9 (skip Stage 6 — test environment re-deployment is not required for review feedback fixes). If `totalRetryCount` ≥ 60, stop and escalate to user.
     - If N: continue polling for `/approve`

3. **Auto-merge the MR** — after `/approve` is detected:
   - Check MR merge status via GitLab API:
     ```
     GET <gitlabHost>/api/v4/projects/<urlEncodedProjectPath>/merge_requests/<mrIid>
     Header: PRIVATE-TOKEN: <token>
     ```
   - If MR `state` is already `merged` → MR was manually merged by the reviewer, proceed directly
   - If MR `state` is `opened` → accept the MR via GitLab API:
     ```
     PUT <gitlabHost>/api/v4/projects/<urlEncodedProjectPath>/merge_requests/<mrIid>/merge
     Header: PRIVATE-TOKEN: <token>
     ```
     - If merge succeeds → proceed
     - If merge fails:
       - If error is "already merged": wait 5 seconds, re-check MR state via GET API. If state is now `merged`, proceed — this was a race condition with a manual merge.
       - If error indicates "pipeline still running": wait 30 seconds and retry, up to **20 retries** (10 minutes) for this specific reason before escalating.
       - If error indicates "merge conflict": report immediately:
         > "Merge conflict on MR <mrIid> for <TaskId>. Please resolve conflicts manually and confirm."
         Wait for user confirmation, then proceed.
       - Other errors: retry up to 3 times with 30-second backoff, then escalate:
         > "Auto-merge failed for MR <mrIid>: <error>. Please merge manually and confirm."
         Wait for user confirmation, then proceed.

**Output:** Code review approved, MR merged
**Transition:** Proceed to Stage 10
