# Code Quality Reviewer Prompt Template

Use this template when dispatching a code quality reviewer subagent.

**Purpose:** Verify implementation is well-built (clean, tested, maintainable)

**Only dispatch after spec compliance review passes.**

**Agent type:** `superpowers:code-reviewer` (read-only, cannot modify code)

The agent definition already contains the full review checklist (code quality, architecture, testing, etc.). The dispatch prompt only needs to provide the task-specific context:

```
Agent(
  subagent_type="superpowers:code-reviewer",
  description="Review code quality for Task N",
  prompt="Review the code quality of Task N: [task name]

         What was implemented: [from implementer's report]
         Plan/Requirements: Task N from [plan-file]
         Base SHA: [commit before task]
         Head SHA: [current commit]
         Description: [task summary]

         Use `git diff --stat BASE_SHA..HEAD_SHA` and `git diff BASE_SHA..HEAD_SHA` to review changes.

         In addition to standard code quality concerns, also check:
         - Does each file have one clear responsibility with a well-defined interface?
         - Are units decomposed so they can be understood and tested independently?
         - Is the implementation following the file structure from the plan?
         - Did this implementation create new files that are already large, or significantly grow existing files? (Don't flag pre-existing file sizes — focus on what this change contributed.)"
)
```

**Code reviewer returns:** Strengths, Issues (Critical/Important/Minor), Assessment
