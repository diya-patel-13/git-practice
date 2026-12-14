# Git Team Practice

A hands-on Git and GitHub workshop for a five-person team. This repository is a practice space, not an application: exercises use plain text files to simulate common team workflows and problems.

## What we practice

- Working in feature branches, making commits, opening pull requests, and reviewing changes.
- Creating and resolving merge conflicts, including conflicts during rebase.
- Understanding push rejections and comparing merge, rebase, and squash strategies.
- Safely undoing or moving work with revert, reset, cherry-pick, and stash.
- Handling dependent branches and pull requests, then integrating a team sprint.

## Repository files

- `team.txt` — team member assignments
- `project.txt` — project details and status
- `tasks.txt` — team tasks
- `decisions.txt` — project decisions
- Other `.txt` files — supporting practice and exercise notes

## Workshop guidelines

Use separate feature branches for independent work and review changes through pull requests. Understand both sides before resolving a conflict, inspect the full file afterward, and verify the commit history. Never force-push to `main` or use destructive reset operations on a shared branch.
