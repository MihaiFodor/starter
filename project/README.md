# Project

This folder holds the codebase. It is the only folder committed to `main`.

Everything that describes the project (scope, plan, architecture, tasks, features, tutorials) lives in `project-documentation/`, on a separate branch of the same name.

> This is a starter. When a project begins, replace this README with the real one, but keep the setup, layout and workflow sections.

## Repository layout

| Folder | Branch | Contents |
| --- | --- | --- |
| `project/` | `main` | Code only |
| `project-documentation/` | `project-documentation` | Documentation only |

The documentation branch shares no history with `main`. It is checked out next to the code as a [git worktree](https://git-scm.com/docs/git-worktree), so both folders are available at once and you never switch branches to read or edit docs.

## Start a new project from this starter

1. Create a new, empty repository for the project.
2. Copy both branches into it (these commands work in Bash and PowerShell):

   ```sh
   git clone git@github.com:MihaiFodor/starter.git my-app
   cd my-app
   git branch project-documentation origin/project-documentation
   git remote set-url origin <new-repository-url>
   git push -u origin main project-documentation
   ```

3. Do the [setup after cloning](#setup-after-cloning).
4. Set the task prefix in `project-documentation/task-template.md` (the starter uses `PROJ`).
5. Write your ideas in `project-documentation/project-brief.md`, then ask the AI agent to run the planning session.

## Setup after cloning

Every developer does this once per clone, from the repository root. It checks out the documentation, keeps it out of `main`, and creates a local `CLAUDE.md` so Claude loads both sets of rules when opened at the root.

Bash:

```sh
git worktree add project-documentation project-documentation
printf '\n/project-documentation/\n/CLAUDE.md\n' >> .git/info/exclude
printf '@project/CLAUDE.md\n@project-documentation/CLAUDE.md\n' > CLAUDE.md
```

PowerShell:

```powershell
git worktree add project-documentation project-documentation
Add-Content .git/info/exclude "", "/project-documentation/", "/CLAUDE.md"
Set-Content CLAUDE.md "@project/CLAUDE.md", "@project-documentation/CLAUDE.md"
```

`git status` at the root should now report a clean tree. Open Claude at the repository root, not inside one of the folders.

## Workflow

Each task has its own branch, named after the task: `feat/PROJ-01` or `bug/PROJ-01`.

```sh
# 1. Claim the task in project-documentation (status: in-progress) and push it

# 2. Branch from an up-to-date main
git switch main
git pull --ff-only
git switch -c feat/PROJ-01

# 3. Implement, test, commit

# 4. Merge with a merge commit, like a manual merge request
git switch main
git pull --ff-only
git merge --no-ff feat/PROJ-01 -m "Merge feat/PROJ-01: short task name"
git push

# 5. Delete the source branch
git branch -d feat/PROJ-01
git push origin --delete feat/PROJ-01   # only if the branch was pushed

# 6. Close the task and update the documentation
```

The full rules are in [CLAUDE.md](CLAUDE.md). They apply to people and AI agents alike. Documentation rules are in `project-documentation/CLAUDE.md`.
