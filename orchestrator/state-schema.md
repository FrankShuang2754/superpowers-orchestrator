# Orchestrator State Schema

**Current schema version:** `14`

## Complete State File Structure

```json
{
  "schemaVersion": 14,
  "taskId": "FS-001",
  "jiraDescription": "...",
  "userRequest": "optional — user's original request if no JIRA task was initially provided",
  "currentStage": "stage-3-development",
  "currentPhase": "phase-3c",
  "stageStatus": "in_progress",
  "devBranch": "FS-001",
  "featureBranch": "feature-FS-001",
  "completedStages": ["stage-1-acquire", "stage-2-branch"],
  "completedPhases": ["phase-3a", "phase-3b"],
  "stageRetryCount": { "stage-4-review": 0, "stage-5-push": 0, "stage-8-build": 0, "stage-8-sonar": 0 },
  "totalRetryCount": 0,
  "failureHistory": [
    {
      "stage": "stage-8-sonar",
      "reason": "sonar quality gate failed",
      "timestamp": "2026-04-17T12:00:00Z",
      "fixAttempts": [
        {
          "attempt": 1,
          "approach": "added tests for PaymentService lines 45-67",
          "result": "coverage improved 65% → 72%, still below threshold",
          "filesModified": ["src/test/java/.../PaymentServiceTest.java"]
        }
      ]
    }
  ],
  "pendingClarification": null,
  "totalClarifications": 0,
  "consecutiveRollbacks": 0,
  "clarificationHistory": [],
  "mergeRequestUrl": null,
  "cicd": {
    "appId": 12345,
    "programName": "my-program",
    "gitlabUrl": "http://gitlab.myhexin.com/group/project.git",
    "sonarPipelineId": 678,
    "deployPipelineId": 789,
    "projectKey": "group:project"
  },
  "phaseContext": {
    "phase-3a": {
      "keyDecisions": ["使用策略模式处理多种支付方式"],
      "risksIdentified": ["退款流程尚未明确"],
      "contextForNextPhase": "用户偏好简单方案，避免过度抽象"
    },
    "phase-3b": null,
    "phase-3c": null
  },
  "artifacts": {
    "specPath": ".ai/specs/FS-001-design.md",
    "planPath": ".ai/plans/FS-001.md",
    "decisionsPath": ".ai/decisions/FS-001.md",
    "originalRequirementsPath": ".ai/specs/FS-001-original-requirements.md"
  },
  "updatedAt": "2026-04-17T10:00:00Z"
}
```

## Valid `stageStatus` Values

| Value | Meaning |
|-------|---------|
| `in_progress` | Stage is actively being worked on |
| `verification_failed` | Stage 5 verification or Stage 8 sonar check failed, awaiting fix + retry |
| `pending_clarification` | Paused waiting for external clarification |
| `cancelled` | User cancelled, work preserved for possible resume |
| `abandoned` | User abandoned during brainstorming |
| `completed` | All stages finished |

## Migration Rules

On session resume, check `schemaVersion`. If missing or lower than current version, apply rules sequentially:

- **v0/missing → v1:** add `userRequest: ""`, `currentPhase: ""`, `completedPhases: []`, `failureHistory: []`, `featureBranch: null`, `schemaVersion: 1`
- **v1 → v2:** add `retryCount: 0`, `schemaVersion: 2`
- **v2 → v3:** add `pendingClarification: null`, `schemaVersion: 3`
- **v3 → v4:** add `totalRetryCount: 0`, `schemaVersion: 4`
- **v4 → v5:** add `cicd: { "appId": null, "programName": "", "gitlabUrl": "", "sonarPipelineId": null, "projectKey": "" }`, rename `retryCount` → `stageRetryCount: { "stage-4-push": 0, "stage-5-sonar": 0 }` (remove old `retryCount` field), reset to 0 because the old `retryCount` was a single cumulative number across all stages and cannot be reliably attributed to any specific stage — this is intentional data loss, the old cumulative total is discarded, `schemaVersion: 5`
- **v5 → v6:** add `cicd.deployPipelineId: null`, `schemaVersion: 6`
- **v6 → v7:** add `mergeRequestUrl: null`, rename `stageRetryCount["stage-5-sonar"]` → `stageRetryCount["stage-7-sonar"]` (reset to 0 — the Sonar stage was renumbered from stage 5 to stage 7, and the old count under the old key is discarded since it tracks a different stage concept), replace `stage-5-sonar` with `stage-7-sonar` in `completedStages` and `failureHistory` entries, replace `stage-6` with `stage-5-deploy` and `stage-7` with `stage-6-merge` in `completedStages`, `schemaVersion: 7`
- **v7 → v8:** replace `stage-8` with `stage-9-deploy` in `completedStages` (review+merge completed → deploy is next), replace `stage-8` with `stage-8-review` in `currentStage` and `failureHistory[].stage` (review stage was in progress or failed), `schemaVersion: 8`
- **v8 → v9:** add `phaseContext: { "phase-3a": null, "phase-3b": null, "phase-3c": null }`, add `artifacts.decisionsPath: ""`, add `fixAttempts: []` to each entry in `failureHistory` that lacks it, `schemaVersion: 9`
- **v9 → v10:** replace `stage-1` with `stage-1-acquire`, `stage-2` with `stage-2-branch`, and `stage-3` with `stage-3-development` in `completedStages`, `currentStage`, and `failureHistory[].stage`, `schemaVersion: 10`
- **v10 → v11:** add `artifacts.originalRequirementsPath: ""`, `schemaVersion: 11`
- **v11 → v12:** add `totalClarifications: 0`, `consecutiveRollbacks: 0`, `clarificationHistory: []`, add `type: ""` to `pendingClarification` if non-null, `schemaVersion: 12`
- **v12 → v13:** add `stageRetryCount["stage-4-review"]: 0`, rename all stage identifiers in `currentStage`, `completedStages`, `failureHistory[].stage`, and `stageRetryCount` keys:
  - `stage-4-push` → `stage-5-push`
  - `stage-5-deploy` → `stage-6-deploy`
  - `stage-6-merge` → `stage-7-merge`
  - `stage-7-sonar` → `stage-8-sonar`
  - `stage-8-review` → `stage-9-review`
  - `stage-9-deploy` → `stage-10-deploy`
  `schemaVersion: 13`
- **v13 → v14:** add `stageRetryCount["stage-8-build"]: 0`, `schemaVersion: 14`

## Migration Process

1. Read state file
2. If `schemaVersion` is missing or < 14, apply migration rules sequentially (v0→v1→v2→v3→v4→v5→v6→v7→v8→v9→v10→v11→v12→v13→v14)
3. Write migrated state file back
4. Report to user: "State file for \<TaskId\> migrated from schema v\<old\> to v\<new\>."
5. **Validate migrated state for internal consistency:**
   - If `stageStatus` is `pending_clarification` but `pendingClarification` is null: reset `stageStatus` to `in_progress` and log warning: "State inconsistency corrected: stageStatus was pending_clarification but pendingClarification was null."
   - If `completedPhases` contains `phase-3a` but `phaseContext["phase-3a"]` is null: remove `phase-3a` (and any later phases) from `completedPhases` and log warning: "Phase 3a context missing — will re-run brainstorming."
   - If `mergeRequestUrl` is non-null but `featureBranch` is null: set `featureBranch` to `feature-<taskId>` (infer from taskId)
6. Proceed with normal resume flow

**When updating the orchestrator:** If new fields are added to the state file, increment the schema version and add a new migration rule here. Always provide sensible defaults so old tasks can continue without data loss.
