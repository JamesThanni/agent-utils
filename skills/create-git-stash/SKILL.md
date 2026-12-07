---
name: create-git-stash
description: "Create a git stash with a clear message from a ticket name or short label. Use when user asks to stash, shelve, or set aside current changes."
disable-model-invocation: true
---

# Create Git Stash

Stash current changes with a named message.

## Steps

1. Take label from args (ticket name or text). If missing, use current branch name.
2. Run `git status --short`. If clean, say so and stop.
3. If untracked files exist, ask whether to include them (`-u`).
4. Run `git stash push [-u] -m "<label>"`. Message: ticket ID first, e.g. `PROJ-123 wip login form`.
5. Run `git stash list | head -1`. Report entry.

## Rules

- Never `git stash drop` or `clear`.
- Never stash ignored files (`-a`).
