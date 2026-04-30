---
name: deploy
description: "Deploy a branch to test environment via CI/CD pipeline. Dispatched as a subagent by the orchestrator at Stage 5 (dev branch) and Stage 9 (feature branch)."
---

# Deploy to Test Environment

Trigger a CI/CD deployment pipeline for a given branch and poll until completion.

## Input Parameters (provided in dispatch prompt)

| Parameter | Description |
|-----------|-------------|
| `deployPipelineId` | CD pipeline ID |
| `programName` | Program name bound to the application |
| `branch` | Branch to deploy (e.g., `FS-001` or `feature-FS-001`) |
| `taskId` | JIRA task ID (for reporting) |

## Procedure

### Step 1: Trigger Deployment

Use `mcp__cicd__pipelines_run_pipeline`:
- `pipelineId`: `deployPipelineId`
- `programBranch`: `[{ "program": "<programName>", "branch": "<branch>" }]`

If `deployPipelineId` is null or missing, return immediately:
```
DEPLOY_RESULT:
  status: failed
  reason: deployPipelineId is missing — user must provide it
  pipeline_history_id: null
```

Record the returned `pipeline_history_id`.

### Step 2: Query Pipeline Structure

Use `mcp__cicd__pipelines_list_pipeline_stages` with `deployPipelineId` to get the pipeline stage/step structure. Identify the **last step** of the last stage — this is the "测试确认通过" (test confirmation) step, which is a manual gate that does not affect actual deployment. Record its `stepId` as `ignoreStepId`.

### Step 3: Poll for Completion

Use `mcp__cicd__pipelines_get_run` with the `pipeline_history_id`.

- Poll every 30 seconds, maximum 30 retries (15 minutes)
- **Ignore the last step** (`ignoreStepId`): when evaluating pipeline status, treat the pipeline as succeeded if all steps **except** the last test-confirmation step have succeeded — even if the overall pipeline status still shows running/pending due to that step
- If all non-ignored steps succeed → return success
- If any non-ignored step fails → return failure with details
- If timeout (30 retries exhausted) → return timeout

### Step 4: Return Result

Return in this exact format:

**On success:**
```
DEPLOY_RESULT:
  status: succeeded
  branch: <branch>
  pipeline_history_id: <id>
  message: <branch> deployed to test environment successfully
```

**On failure:**
```
DEPLOY_RESULT:
  status: failed
  branch: <branch>
  pipeline_history_id: <id>
  reason: <pipeline failure details>
```

**On timeout:**
```
DEPLOY_RESULT:
  status: timeout
  branch: <branch>
  pipeline_history_id: <id>
  reason: Pipeline did not complete within 15 minutes
```

## Constraints

- Do NOT modify any files or code
- Do NOT skip polling — always wait for a definitive pipeline result
- Do NOT interpret deployment failure as a code issue — just report the status
