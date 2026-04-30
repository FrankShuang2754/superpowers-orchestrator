---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# Executing Plans

## Overview

Load plan, review critically, execute all tasks, report when complete.

**Announce at start:** "I'm using the executing-plans skill to implement this plan."

**Note:** If subagents are available, prefer superpowers:subagent-driven-development for better quality and faster iteration.

## TDD is Mandatory

Every task that produces code MUST follow strict TDD (superpowers:test-driven-development):
- Write failing test FIRST, verify it fails, then write minimal code to pass
- Every requirement/behavior must have a corresponding test
- Edge cases and error paths must be covered
- No production code without a failing test. No exceptions.

If the plan includes TDD steps, follow them exactly. If a task lacks explicit TDD steps, apply TDD yourself — write the failing test before the implementation.

## The Process

### Step 1: Load and Review Plan
1. Read plan file
2. Review critically - identify any questions or concerns about the plan
3. If concerns: Raise them with your human partner before starting
4. If no concerns: Create TodoWrite and proceed

### Step 2: Execute Tasks

For each task:
1. Mark as in_progress
2. Follow each step exactly (plan has bite-sized steps)
3. Verify TDD compliance: test written before implementation, test fails before code, test passes after code
4. Run verifications as specified
5. Mark as completed

### Step 3: Complete Development

After all tasks complete and verified:
- Announce: "All plan tasks complete and verified. Returning control to orchestrator."
- Do NOT invoke finishing-a-development-branch or any other skill. The orchestrator manages the next stage.

## When to Stop and Ask for Help

**STOP executing immediately when:**
- Hit a blocker (missing dependency, test fails, instruction unclear)
- Plan has critical gaps preventing starting
- You don't understand an instruction
- Verification fails repeatedly

**Ask for clarification rather than guessing.**

## When to Revisit Earlier Steps

**Return to Review (Step 1) when:**
- Partner updates the plan based on your feedback
- Fundamental approach needs rethinking

**Don't force through blockers** - stop and ask.

## Remember
- Review plan critically first
- Follow plan steps exactly
- TDD is mandatory: no production code without a failing test first
- Don't skip verifications
- Reference skills when plan says to
- Stop when blocked, don't guess
- Never start implementation on main/master branch without explicit user consent

## Integration

**Required workflow skills:**
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:orchestrator** - Returns control to orchestrator after all tasks complete

**Subagents MUST use:**
- **superpowers:test-driven-development** - TDD is mandatory for every task that produces code

**Optional:**
- **superpowers:using-git-worktrees** - Recommended for standalone usage (outside orchestrator). When dispatched by the orchestrator, branch isolation is already handled in Stage 2.
