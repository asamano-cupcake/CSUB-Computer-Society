# GitHub Workshop and Workflow Skill

This directory contains the `git-github-workflow` skill created for Codex. The skill gives Codex a repeatable way to work with Git and GitHub while preserving existing work, following repository conventions, reviewing changes before commits, and verifying the result after a push.

## Why this exists

This project was used to create a hands-on workshop introducing students to GitHub. The workshop followed GitHub's [Hello World tutorial](https://docs.github.com/en/get-started/using-github/hello-world) and added an in-person demonstration of the Git commands behind the web interface.

By the end of the event, students had worked on their own GitHub pages as personal portfolios. Each portfolio gave them a place to showcase projects, practice presenting their work, and continue building a public record of what they create.

## What students practiced

- Creating and understanding a repository
- Creating branches and making commits
- Opening and merging pull requests
- Using Git from the command line alongside GitHub in the browser
- Building a personal GitHub portfolio page
- Presenting projects and collaborating through a shared workflow

Example commands demonstrated during the workshop included:

```bash
git clone <repository-url>
git status
git switch -c <branch-name>
git add <file>
git commit -m "Describe the change"
git push -u origin <branch-name>
```

## How Codex and GitHub work together

The skill is an example of a seamless workflow between an AI coding assistant and GitHub. Codex can inspect a repository, identify existing work, make a focused change, review the staged diff, commit it, and verify the destination branch before publishing it. The process keeps the human in control while making routine repository work easier to understand and repeat.

The skill is located at:

`.agents/skills/git-github-workflow/SKILL.md`

It is intended as both a practical workflow guide and a teaching example: students can see how the same ideas from the workshop—repositories, branches, commits, remotes, and verification—also support an AI-assisted development flow.

## Workshop outcome

The goal was not only to teach GitHub commands. It was to help students leave with a working personal portfolio, a clearer understanding of how software changes move from a local computer to GitHub, and an example of how tools such as Codex can support that process responsibly.
