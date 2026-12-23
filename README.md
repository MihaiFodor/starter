# Project documentation

This branch holds everything that describes the project, and no code. The code is in `project/` on `main`.

The branch is checked out next to the code as a git worktree. See "Setup after cloning" in `project/README.md` on `main`.

## Contents

| Path | Purpose |
| --- | --- |
| `project-brief.md` | The raw ideas and requirements, written by you |
| `scope.md` | What is in and out of the project, as agreed |
| `project-architecture.md` | How the system is built, and why. Blank until planning |
| `project-plan.md` | Milestones and progress. Blank until planning |
| `task-list.md` | Index of tasks, one line each |
| `task-template.md` | Task prefix and the template for new tasks |
| `tasks/` | One file per task, such as `tasks/PROJ-01.md` |
| `features/` | One file per feature: current behaviour and key aspects |
| `tutorials/developer-tutorials/` | How to develop the features further |
| `tutorials/user-tutorials/` | How to use the app |

## From idea to code

1. **Brief.** Write everything you have in `project-brief.md`. It can be messy.
2. **Planning session.** The AI agent reads the brief, asks about gaps and compares options where you left a choice open.
3. **Approval.** Once you agree, the agent fills in the scope, architecture, plan and first tasks.
4. **Tasks.** Each task is claimed, built on its own branch and merged to `main`.
5. **Documentation.** After every task, these files are updated to match the code.

## Committing documentation

Commit directly to `project-documentation`, without sub-branches. Keep commits small and push often, so everyone works from the current state. Run these inside this folder:

```sh
git pull --rebase            # before you start editing

git add -A
git commit -m "PROJ-01: claim task"
git pull --rebase            # fetches and replays your commit on top
git push
```

If the rebase reports a conflict, keep both developers' information, then run `git add` and `git rebase --continue`. Never force-push.

The full rules are in [CLAUDE.md](CLAUDE.md).
