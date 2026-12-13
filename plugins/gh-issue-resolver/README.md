# gh-issue-resolver

A Claude Code skill for resolving GitHub issues end-to-end using the `gh` CLI.

## What It Does

- Reads a GitHub issue and treats its plan as the execution contract
- Uses the issue's acceptance criteria as the definition of done
- Checks for blocking sub-issues or task list dependencies
- Self-assigns the issue, sets its native GitHub status to `In progress`, and posts a claim comment naming the agent, a machine nickname, and the UTC time; a local log maps that timestamp to the session. Asks before claiming over an existing claim
- Searches the codebase for references to the issue number (TODOs, FIXMEs, etc.)
- Executes the written plan; stops and asks before any deviation
- After an approved deviation, proposes a surgical issue-body edit and waits for a second yes
- Reviews changes against the acceptance criteria
- Commits with a message that references the issue for auto-close on merge
- Opens a draft pull request assigned to the same person, filling the repository PR template when one exists

## Prerequisites

- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated
- A Git repository with a GitHub remote

## Install

```bash
claude mcp add-plugin github:jaeyeom/claude-toolbox/plugins/gh-issue-resolver
```

## Usage

```
/gh-issue-resolver 42
```

Or describe the task naturally:

```
Resolve GitHub issue #42
```

## Workflow

1. **Read** — Fetches the issue via `gh issue view` and its native status via `gh api`, then extracts the plan and acceptance criteria
2. **Block check** — Parses body for unchecked task list items (`- [ ] #N`); rejects if any are open
3. **In progress** — Shows any existing claim and asks before claiming over it; assigns to self, sets native status to `In progress` via `gh api`, and posts one claim comment via `scripts/claim.sh` (machine nickname, no hostname or path)
4. **Branch** — Creates `issue-N-slug` if currently on the default branch
5. **Execute** — Follows the written plan; codebase search locates planned change sites
6. **Deviation gate** — If reality differs from the plan, stops and waits for a first yes
7. **Issue update** — After an approved deviation, proposes a surgical body edit and waits for a second yes
8. **Review** — Checks completeness against the acceptance criteria
9. **Commit** — Creates a commit with `Resolves #N` for automatic issue closure on merge
10. **Draft PR** — Pushes the feature branch and opens a draft pull request assigned to the same person, filling the repository's default PR template when one exists. If a pull request already exists for the branch, assigns that one instead of creating another.

The issue is intentionally left open with its native status in place — GitHub transitions it to `In review` when the pull request is marked ready for review and closes it as `Done` when merged.
