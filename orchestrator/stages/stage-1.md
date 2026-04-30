# Stage 1: Acquire JIRA Task

**Input:** User provides JIRA task ID (e.g., FS-001)
**Action:**
1. Use JIRA MCP to fetch task details (description, acceptance criteria, related info)
   - If JIRA MCP is unavailable: report error and offer options:
     > "JIRA MCP is unavailable. How would you like to provide requirements?
     > (1) Type in chat — I'll capture the description
     > (2) Provide a requirements file — I'll read it as the task spec
     > (3) Stop — fix MCP configuration first"
     - Option 1: ask user to provide task description and acceptance criteria, store in `jiraDescription` and `userRequest`, then proceed
     - Option 2: ask user for the file path (absolute or relative to project root). Read the file, store its content in `jiraDescription` (with a note like `[From file: <filename>]\n\n<file content>`), save a copy to `.ai/specs/<TaskId>-original-requirements.md`, and set `artifacts.originalRequirementsPath` to `.ai/specs/<TaskId>-original-requirements.md` in the state file. This reference copy is preserved alongside the generated design spec — it gives Phase 3a's brainstormer far richer input than any CLI summary. Proceed.
     - Option 3: stop the workflow
   - If TaskId not found in JIRA: report to user, ask for correct TaskId, then restart Stage 1
2. Display task summary to user for confirmation
   - If user confirms: proceed
   - If user rejects: ask user to provide the correct TaskId, then restart Stage 1. After **3 consecutive rejections**, offer:
     > "Task selection has been rejected 3 times for <TaskId>. (1) Try a different TaskId, (2) Abandon — stop the workflow."
3. **Acquire CI/CD application info** for Sonar scanning and deployment:
   - Parse GitLab URL from git remote: `git remote get-url origin`
     - If this fails (no `origin` remote), stop and report:
       > "No `origin` remote configured. Please add a git remote named `origin` pointing to the GitLab repo and retry."
     - If the URL is in SSH format (`git@<host>:<path>.git`), convert to HTTP: `git@gitlab.myhexin.com:group/project.git` → `http://gitlab.myhexin.com/group/project.git`
   - Use `mcp__cicd__artifact_list_by_gitlab` with the GitLab URL to look up the CI/CD application, and extract the `appId` from the response
   - Use `mcp__cicd__pipelines_get_app_program_gitlab` with the `appId` to get the bound program name and GitLab project info
   - Use `mcp__cicd__application_get_pipelines` with the `appId` to list pipelines:
     - Identify the Sonar scan pipeline (CI type) and record its `pipelineId` as `sonarPipelineId`
     - Identify the deployment pipeline (CD type) and record its `pipelineId` as `deployPipelineId`
   - If CI/CD MCP is unavailable: ask user to provide the info manually:
     > "CI/CD MCP is unavailable. Please provide: (1) program name, (2) Sonar scan pipeline ID, (3) deployment pipeline ID."
   - Store all acquired info in state file under `cicd`:
     - `appId`, `programName`, `gitlabUrl`, `sonarPipelineId`, `deployPipelineId`, `projectKey` (derived from GitLab URL path: replace all `/` with `-` except the last `/` before the project name, which becomes `:`. E.g., `10jqka/ifund/thsjj-jj-positionqueryweb` → `10jqka-ifund:thsjj-jj-positionqueryweb`)
   - **Validate acquired CI/CD fields:** after storing, check that `sonarPipelineId` and `deployPipelineId` are non-null. If either is null, warn user immediately:
     > "Warning: <field> could not be determined from CI/CD MCP. Stage 8 (Sonar) / Stage 6 (Deploy) will require you to provide it manually when reached."
     Continue — the missing IDs will be requested in the relevant stage.

**Output:** Task context and CI/CD info loaded, ready to create branch
**Transition:** Proceed to Stage 2
