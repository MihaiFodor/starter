# Documentation rules

This folder is a git worktree of the `project-documentation` branch. It holds documentation only, never code. The code is in `project/` on `main`, and its rules are in `project/CLAUDE.md`.

The documentation must always describe the current state of the project. Keeping it current is part of every task.

## Finding context

Load as little as possible, in this order:

1. Read the relevant file in `features/`. This is the main source of context.
2. Search by task ID, file path, symbol or error message before opening files, then read only what matches. Pass `project-documentation` as the explicit search path, because many tools skip it when searching from the repository root.
3. Read the current task file and its direct dependencies.
4. Read older task files only when the feature file and the code do not explain why something is the way it is.
5. Read `task-list.md` only to pick, create or check the status of a task, or to trace complicated history. Never load the whole `tasks/` folder.

## Planning session

Run this when `project-brief.md` is filled in and `project-plan.md` and `project-architecture.md` are blank. Write no code during it.

1. Read the whole brief.
2. Ask the user about gaps, contradictions and assumptions that would change the result.
3. Where a technology choice is open, compare realistic options against the requirements and recommend one.
4. Summarise the proposed scope, architecture and milestones, and wait for the user's approval.
5. After approval, write:
   - `scope.md`: complete every section
   - `project-architecture.md`: overview, technologies, components, data model, integrations, and key decisions with reasons and rejected options
   - `project-plan.md`: milestones in order, each with its goal, tasks and status
   - the first tasks in `tasks/`, with matching lines in `task-list.md`
   - "Project specifics" in `project/CLAUDE.md`, as part of the first code task

Never rewrite `project-brief.md`. It is the user's original input. Later changes go into `scope.md`.

## Working on a task

1. **Pull** this branch.
2. **Check** that the task fits `scope.md` and that its dependencies are `done`.
3. **Claim** it: set `status: in-progress` and `assignee` in the task file, update `task-list.md`, commit and push. Do this before writing code, so nobody else starts the same task.
4. **Implement** it by the rules in `project/CLAUDE.md`. Tick checklist items as they are completed.
5. **Merge** the code, then complete the next section.

If a task cannot continue, set it to `blocked` and write the reason in its notes.

## After every task

Do all of this before starting another task:

- [ ] **Task file:** write the implementation notes and search keys, set `status: done` and `completed`.
- [ ] **`task-list.md`:** move the task's line to Closed.
- [ ] **Feature file:** create or update `features/<name>.md` to match the code as it is now.
- [ ] **Developer tutorials:** update how to develop the feature further, if that changed.
- [ ] **User tutorials:** update how to use the app, if anything the user sees changed.
- [ ] **`project-architecture.md`:** update it if the structure, technologies or decisions changed.
- [ ] **`project-plan.md`:** update progress, and any milestones that changed.
- [ ] **Commit and push** this branch.

## Task files

- Create tasks from `task-template.md`, as `tasks/<ID>.md`. The prefix is defined at the top of that file.
- Use the next free number, with at least two digits. Pull first and push the new task straight away. If someone else took the number, renumber the task that was not pushed yet.
- The task file is the source of truth. `task-list.md` is only an index; if they differ, correct the index.
- Keep a task small enough for one branch. Split it if it is not.
- Do not rewrite closed tasks. If the work changes later, create a new task that refers to the old one.

### Notes that can be found by searching

A future reader will start from code, not from the task number. End the notes with search keys, written exactly as they appear in the code:

- file paths, and names of functions, classes, endpoints, tables and settings
- the literal text of error messages
- words someone would use to describe the problem

## Feature files

One file per feature, named in kebab-case: `features/user-login.md`. The name is also the `@feature` tag in the code. Describe the present state and edit in place; the history belongs in the tasks. Use this structure:

```markdown
# User login

One or two sentences on what the feature does and for whom.

## Behaviour
## Key aspects
Design decisions, constraints and pitfalls.

## Code
Main paths and entry points.

## Related tasks
- PROJ-01: why it matters to this feature

## Search keys
```

## Tutorials

- `tutorials/developer-tutorials/`: how to extend or change a feature, with real paths and commands.
- `tutorials/user-tutorials/`: how to use the app, step by step, without technical detail.
- One topic per file, named in kebab-case.

## Writing style

- Every file except the brief is cleanly formatted: one title, clear headings, short paragraphs and lists.
- State each fact in one place and link to it from elsewhere.
- Remove outdated text instead of adding corrections below it.

## Committing

- Commit directly to `project-documentation`. Never create sub-branches.
- Commit small and often: commit, `git pull --rebase`, push. Pull before editing.
- Run git commands from inside `project-documentation/`. From the repository root they act on the code branch.
- Start messages with the task ID when there is one: `PROJ-01: close task`.
- Never force-push, and never commit code here.
