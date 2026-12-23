# Task template

**Task prefix:** `PROJ`

Set the prefix once for each project. Task IDs are the prefix and a number, such as `PROJ-01`.

To create a task, copy the block below into `tasks/<ID>.md`, replace the placeholders and add a line to `task-list.md`.

- `type`: `feat` or `bug`
- `status`: `todo`, `in-progress`, `blocked` or `done`
- `dependencies`: IDs of tasks that must be done first, such as `[PROJ-01, PROJ-02]`
- `feature`: name of the file in `features/`, without `.md`
- `branch`: `<type>/<ID>`
- Dates: `YYYY-MM-DD`

```markdown
---
id: PROJ-00
name: Short task name
type: feat
status: todo
dependencies: []
feature: feature-name
branch: feat/PROJ-00
assignee:
created: YYYY-MM-DD
completed:
---

# PROJ-00: Short task name

## Description

What is needed and why. For a bug: steps to reproduce, expected result and actual result.

## Implementation checklist

- [ ] First step
- [ ] Tests written and passing
- [ ] Merged to `main` with `--no-ff`, source branch deleted
- [ ] Documentation updated ("After every task" in `CLAUDE.md`)

## Notes after implementation

### What was done

### Why it was done this way

Decisions, and options that were rejected.

### Gotchas

### Search keys

File paths, symbols, error messages and keywords, exactly as they appear in the code.
```
