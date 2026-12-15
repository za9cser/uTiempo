# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues in `za9cser/uTiempo`. Use the `gh` CLI for all operations.

## Conventions

- Create an issue: `gh issue create --title "..." --body "..."`.
- Read an issue: `gh issue view <number> --json number,title,body,labels,comments`.
- List issues: `gh issue list --state open --json number,title,body,labels,comments`.
- Comment: `gh issue comment <number> --body "..."`.
- Apply or remove labels: `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- Close: post an explanatory comment, then run `gh issue close <number>`.
- Use native GitHub sub-issues and blocking dependencies when available. Otherwise record `Part of #<parent>` or `Blocked by: #<n>` at the top of the issue body.

Infer the repository from `git remote -v`. File issues only into the user's own repository, never into `mattpocock/skills`.

## Pull requests as a triage surface

**PRs as a request surface: no.**

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read the corresponding GitHub issue.
