# 5-Person Git Practical Workshop

This repository is a hands-on Git and GitHub practice project for five team members. It uses only text files and deliberately creates real team situations such as merge conflicts, push rejection, rebase conflicts, dependent pull requests, and shared-branch mistakes.

The goal is to create problems, understand how Git produced them, resolve them without losing work, and verify the final commit history.

## Repository purpose

This project does not contain an application or codebase. It is used to practice:

- Feature branches and pull requests
- Merge conflicts and conflict resolution
- Push, pull, merge, and rebase workflows
- Squash, merge, and rebase-and-merge strategies
- Revert, reset, cherry-pick, and stash operations
- Dependent feature branches and stacked pull requests
- Team review, integration, and sprint collaboration

## Team responsibilities

| Person | Responsibility | Main practice area |
|---|---|---|
| Person 1 | Team management | `team.txt` |
| Person 2 | Project documentation | `project.txt` and README updates |
| Person 3 | Task management | `tasks.txt` |
| Person 4 | Technical decisions | `decisions.txt` |
| Person 5 | Review and integration | Pull request review and final integration |

## Repository files

- `team.txt` - Team member assignments
- `project.txt` - Project name, status, technology, and project details
- `tasks.txt` - Task assignments and progress
- `decisions.txt` - Technical or project decisions
- `README.md` - Workshop documentation
- Additional `.txt` files - Supporting changes and practical exercise notes

## Workshop phases

### 1. Independent branches and merging

Each person creates a feature branch, makes at least two commits, pushes the branch, and opens a pull request. Person 5 reviews and merges the pull requests one at a time. Because each person normally changes a different file, these merges should complete without conflicts.

### 2. Merge conflicts

The team practices single-line conflicts, three-way conflicts, and conflicts involving the same file. Participants compare both changes, discuss the correct result, preserve agreed information, remove conflict markers, and verify the resolved file.

Different lines in the same file can merge automatically. Changing the same line by multiple people commonly creates a conflict.

### 3. Push and pull conflicts

The team uses a temporary shared `integration-lab` branch to reproduce rejected pushes. A second participant's push fails when the remote branch has a commit that is missing locally. The participant then integrates the remote commit with merge or rebase and compares the resulting history.

### 4. Rebase conflicts

Participants rebase feature branches onto updated main branches and resolve conflicts one commit at a time. They compare merge and rebase behavior:

- Merge preserves branch histories and can add a merge commit.
- Rebase replayes commits onto a newer base and creates a linear history.
- Rebase rewrites commit IDs, so it must not be used casually on shared published branches.

### 5. Merge strategies and commit history

The exercises compare:

- **Normal merge** - Keeps the feature branch history and may create a merge commit.
- **Squash merge** - Combines feature commits into one commit on main.
- **Rebase and merge** - Replays feature commits onto main for a linear history.

### 6. Reset, revert, and cherry-pick

The team practices undoing work in different situations:

- **Revert** - Creates a new commit that reverses a published commit.
- **Soft reset** - Removes a commit while keeping staged changes.
- **Mixed reset** - Removes a commit while keeping unstaged changes.
- **Hard reset** - Removes a disposable commit and discards tracked changes.
- **Cherry-pick** - Applies one selected commit to another branch.

Resetting published shared commits is dangerous because it rewrites history. Revert is the safer default for shared branches.

### 7. Stash and recovery

Participants save unfinished changes while switching branches. They practice listing, applying, and dropping stashes, including stashes containing older changes or untracked files. Stash is temporary storage, not a replacement for committed work.

### 8. Dependent pull requests

Participants create Feature B that depends on an under-review Feature A and try merge, rebase, cherry-pick, and stacked pull request approaches. They learn how to keep dependent work organized without accidentally including unrelated commits.

### 9. Real-world sprint challenge

The final exercise combines the techniques in a five-person sprint. Each participant works on an assigned feature branch, resolves conflicts, reviews pull requests, updates dependent branches, and integrates the completed work on `main`.

## Standard branch workflow

1. Clone the repository and synchronize `main`.
2. Create a descriptive feature branch.
3. Make focused commits with clear messages.
4. Push the branch to GitHub.
5. Open a pull request and request a review.
6. Resolve any conflicts against the latest target branch.
7. Recheck the full modified file and test or verify the result.
8. Merge after review and synchronize the local `main` branch.

## Safety rules

- Never force-push `main`.
- Keep `main` protected and update it only through approved pull requests.
- Never use `git reset --hard` on a shared working branch.
- Do not blindly accept current or incoming conflict changes.
- Inspect the complete file after resolving a conflict.
- Verify both the commit history and the final file contents.
- Try to resolve conflicts independently before asking for help.
- Preserve every contributor's work and agree on the final result.

## Useful verification commands

```bash
git status
git log --oneline --graph --decorate --all
git diff
git branch -a
git remote -v
```

A completed exercise should have the expected final text files, no unresolved conflict markers, and a commit history that correctly shows the integration and conflict-resolution steps.
