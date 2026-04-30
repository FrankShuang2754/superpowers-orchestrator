# Stage 7: Merge to Feature Branch

**Action:**
1. Check if feature branch `feature-<TaskId>` already exists via code management MCP (`mcp__code-manager__code_list_branch`)
   - If exists: check whether it was created for this task or is a leftover from a previous abandoned task. If the branch tip contains commits with message prefixes unrelated to `<TaskId>`, warn:
     > "Feature branch `feature-<TaskId>` already exists and may contain unrelated commits. (1) Use it anyway, (2) Delete and recreate from master."
   - If not: create it via code management MCP (`mcp__code-manager__code_fork_feature`)
   - Record `featureBranch` as `feature-<TaskId>` in state file (if not already set)
   - If code management MCP is unavailable: report error and stop:
     > "Code management MCP is unavailable. Stage 7 requires it to create/merge branches remotely. Please configure the MCP and resume with `/orchestrator <TaskId>`."
2. Check if an open MR already exists (from a previous Stage 7 run) by reading `mergeRequestUrl` from state file:
   - If `mergeRequestUrl` is set: check MR status via GitLab API. If the API call fails (non-2xx or network error), assume MR is still open and skip re-creation — proceed to step 3.
   - If `mergeRequestUrl` is set and MR is still open → skip MR creation, the new push has already updated the MR diff automatically. Proceed to step 3.
   - If `mergeRequestUrl` is null or the MR is closed/merged → create a new MR via code management MCP (`mcp__code-manager__code_merge_branch`), record the `mergeRequestUrl` in state file
   - If merge conflict: report conflicting files and conflict details to user, then ask:
     > "Merge conflict detected in: <file list>. (1) I'll attempt to resolve automatically, (2) You resolve manually."
     - Option 1: dispatch a targeted fix subagent with the conflict details to resolve on dev branch, commit (`<TaskId> fix resolve merge conflicts`), re-push, then retry merge. Maximum **2 auto-resolution attempts**. If still failing after 2 attempts, fall back to Option 2.
     - Option 2: wait for user to confirm conflicts are resolved and pushed, then retry merge
3. Report:
   > "Merge request created for <TaskId>: <mergeRequestUrl>. Proceeding to Sonar scan and code review."

**Output:** MR created (dev → feature), `mergeRequestUrl` recorded in state
**Transition:** Proceed to Stage 8
