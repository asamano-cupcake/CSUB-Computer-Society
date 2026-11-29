---
name: git-github-workflow
description: Perform Git and GitHub workflows across repositories while preserving existing work and following project conventions. Use when inspecting repository state, managing branches, staging or committing changes, synchronizing branches, resolving conflicts, or preparing pull requests.
---

# Git and GitHub workflow

Use this skill for repository operations that change or explain Git state. Work from the repository's existing conventions and preserve work that is outside the user's request.

## Understand the repository

- Read applicable `AGENTS.md` files and contribution guidelines before making changes.
- Identify the repository root, current branch or detached-HEAD state, and intended remote.
- Discover project conventions rather than assuming branch names, test commands, commit formats, merge strategies, or pull-request requirements.

## Inspect existing work

- Check staged, unstaged, and untracked changes before acting.
- Identify changes that existed before the current task, including previously staged work.
- Preserve unrelated edits and previously staged work. Do not reset, clean, checkout, or otherwise discard work unless the user explicitly authorizes it.

## Perform the requested operation

- Follow the user's request and the repository's conventions.
- Stage only changes belonging to the task; avoid broad staging commands when unrelated work is present.
- Review the staged diff before committing.
- Verify the destination branch and remote before pushing or synchronizing.
- Do not rewrite shared history, force-push, or alter remote state without explicit authorization.
- If a command fails, diagnose the cause and current repository state before retrying; do not blindly repeat it.
- When resolving conflicts, understand both sides and preserve intentional work before marking files resolved.
- For pull requests, confirm the source branch, destination branch, commits, and working-tree state before creating or updating the request.

## Validate the result

- Run relevant checks identified from the repository's documentation or project configuration.
- Inspect the final diff and repository state after the operation.
- Verify that any requested commit, push, branch synchronization, or pull request actually succeeded.

## Report completion

- Summarize the operation performed and any files or branches affected.
- Report checks run and any unresolved issues or follow-up needed.
- Include the commit identifier or pull-request link when applicable.
