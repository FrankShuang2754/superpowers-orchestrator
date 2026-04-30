---
name: git-commit-style
description: "Defines git commit message format. All commits MUST follow: <TaskId> <Type> <Message>"
---

## Git Commit Message Format

All commits MUST follow this format:

```
<TaskId> <Type> <Message>
```

### Fields

| Field | Description | Example |
|-------|-------------|---------|
| `<TaskId>` | JIRA task ID | `FS-001`, `FW-002`, `BTW-091` |
| `<Type>` | Commit type | `feat`, `fix`, `docs`, `build`, `refactor`, `test`, `style`, `chore` |
| `<Message>` | Brief summary of the change | `add user login page` |

### Type Reference

| Type | When to use |
|------|------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `build` | Build system or dependencies |
| `refactor` | Code refactoring (no behavior change) |
| `test` | Adding or updating tests |
| `style` | Code style changes (formatting, no logic change) |
| `chore` | Maintenance tasks |

### Examples

```bash
git commit -m "FS-001 feat add user login page"
git commit -m "FW-002 fix resolve null pointer in payment callback"
git commit -m "BTW-091 refactor extract common validation logic"
git commit -m "FS-001 test add unit tests for login service"
git commit -m "FS-001 docs update API documentation"
```

### Rules

- TaskId is **required** — every commit must be traceable to a JIRA task
- Type is **required** — must be one of the types listed above
- Message should be concise and describe **what** changed, not **how**
- Use lowercase for type and message
- No period at the end of the message