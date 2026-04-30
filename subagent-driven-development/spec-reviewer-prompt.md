# Spec Compliance Reviewer Prompt Template

Use this template when dispatching a spec compliance reviewer subagent.

**Purpose:** Verify implementer built what was requested (nothing more, nothing less)

**Agent type:** `superpowers:spec-reviewer` (read-only, cannot modify code)

The agent definition already contains the review methodology and test coverage checks. The dispatch prompt only needs to provide the task-specific context:

```
Agent(
  subagent_type="superpowers:spec-reviewer",
  description="Review spec compliance for Task N",
  prompt="Review spec compliance for Task N: [task name]

         ## What Was Requested

         [FULL TEXT of task requirements — paste here, don't make subagent read file]

         ## What Implementer Claims They Built

         [From implementer's report — status, files changed, test results]

         ## Files to Review

         [List of files the implementer changed]"
)
```
