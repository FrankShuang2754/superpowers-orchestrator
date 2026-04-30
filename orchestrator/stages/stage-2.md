# Stage 2: Create Dev Branch

**Action:**
1. Run `git fetch origin` to sync remote branch state
2. Check if branch `<TaskId>` already exists locally or on remote
   - If exists on remote but not locally: `git checkout -b <TaskId> origin/<TaskId>`
   - If exists locally and on remote: checkout the existing branch, then `git pull` to sync
   - If exists locally but not on remote: checkout the existing branch (remote was deleted, local work is preserved as-is)
   - If not exists anywhere: create and checkout new branch via code management MCP
     - If code management MCP is unavailable: fall back to git directly: `git checkout -b <TaskId> origin/master` (use user-specified base branch if provided)
3. Branch name: `<TaskId>` (e.g., `FS-001`)
4. Ensure `.ai/specs/`, `.ai/plans/`, `.ai/state/`, `.ai/decisions/` directories exist — create any missing ones with `mkdir -p .ai/specs .ai/plans .ai/state .ai/decisions`
5. Create initial state file at `.ai/state/<TaskId>-state.json` (if not already present). Use the schema in `skills/orchestrator/state-schema.md` as reference — set all fields to their empty/null/zero defaults, `schemaVersion: 13`, `taskId: "<TaskId>"`, `devBranch: "<TaskId>"`, `featureBranch: null`, `stageStatus: "in_progress"`, `updatedAt: "<current ISO 8601 timestamp>"`.
6. Commit: `git add .ai/ && git commit -m "<TaskId> chore init task state and directory structure"` (skip if no new files to commit)

**Output:** Dev branch created, state file committed on dev branch
**Transition:** Proceed to Stage 3
