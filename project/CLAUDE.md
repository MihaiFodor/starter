# Code rules

`project/` holds the codebase and is the only folder committed to `main`. Documentation lives in `project-documentation/`, a git worktree of the branch with the same name. Its rules are in `project-documentation/CLAUDE.md`; read them if they are not already loaded.

If `project-documentation/` is missing, follow "Setup after cloning" in `project/README.md` first.

## Before writing code

- Every code change belongs to a task in `project-documentation/tasks/`. If there is none, create it first.
- Every task must fit `project-documentation/scope.md`. If it does not, stop and agree a scope change with the user.
- If `project-plan.md` and `project-architecture.md` are blank, no code is written. Run the planning session described in `project-documentation/CLAUDE.md`.
- Follow `project-architecture.md`. If the task needs a different approach, raise it with the user before implementing.

## Finding context

Load as little as possible, in this order:

1. Read the relevant file in `project-documentation/features/`. This is the main source of context.
2. Search by task ID, file path, symbol or error message before opening files, then read only what matches.
3. Read the current task file and its direct dependencies.
4. Read older task files only when the feature file and the code do not explain why something is the way it is.
5. Read `task-list.md` only to pick, create or check the status of a task, or to trace complicated history. Never load the whole `tasks/` folder.

Pass `project-documentation` as the explicit search path. Git ignores that folder on `main`, so many search tools skip it when searching from the repository root.

```sh
git -C project-documentation grep -l "PROJ-01"           # docs that mention a task
git -C project-documentation grep -l "src/auth/session"  # docs about a file
git grep "@feature user-login" -- project                # code of a feature
git grep "@task PROJ-01" -- project                      # code shaped by a task
```

## Code comments that lead to the docs

Use these tags, in the comment syntax of the language, so that a search leads from code to documentation:

```js
// @feature user-login - session creation and renewal
// @task PROJ-12 - retry once: the provider drops the first request after idle
```

- `@feature <name>` goes at a feature's main entry points. The name matches `features/<name>.md`.
- `@task <ID>` goes beside non-obvious decisions, workarounds and bug fixes.
- Always add a short reason after the tag. The details belong in the task or feature file.
- Do not tag routine code. When code changes, update or remove tags that no longer apply.

## Branches and merging

- One branch per task, created from an up-to-date `main`: `feat/<ID>` or `bug/<ID>`, matching the task's `type`.
- Never commit code directly to `main`. It changes only through task merges.
- Start commit messages with the task ID: `PROJ-01: add login form`.
- Before merging, the checklist is complete and the tests pass.
- Merge with `git merge --no-ff`, never fast-forward or squash. Then push and delete the source branch, locally and on the remote.
- Never commit anything from `project-documentation/`, or any file outside `project/`, to `main` or a task branch.
- Never force-push `main`.

The commands are in `project/README.md`.

## After every task

A task is not finished when its code is merged. Update the documentation before starting anything else, following "After every task" in `project-documentation/CLAUDE.md`.

## Project specifics

Fill in after the planning session: install, run, test and lint commands, and code conventions.
