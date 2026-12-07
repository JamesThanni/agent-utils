---
name: create-git-branch
description: "Create a git branch named from a ticket name. Use when user gives a ticket ID/title and asks to create, start, or switch to a branch for it."
disable-model-invocation: true
---

# Create Git Branch

Create a branch from a ticket name.

## Steps

1. Take ticket name from args. If missing, ask.
2. Build branch name: lowercase, spaces/punctuation → `-`, collapse repeats, trim `-`. Keep ticket ID first.
   - `PROJ-123 Add login page` → `proj-123-add-login-page`
3. Run `git status --short`. If dirty, tell user, ask before continuing.
4. Run `git switch -c <branch>`. If branch exists, ask: switch to it or rename.
5. Report branch name.

## Rules

- Branch from current HEAD unless user names a base.
- Never push.
