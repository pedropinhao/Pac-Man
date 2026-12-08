# Contributing Guide

This document describes how we work on this repository: how to propose changes, what the automated checks verify, and how code review works. Following it keeps `master` stable and ensures both contributors always know what is being merged, and why.

## Table of Contents

1. [Workflow Overview](#workflow-overview)
2. [Branch Naming](#branch-naming)
3. [Commit Messages](#commit-messages)
4. [Local Checks](#local-checks)
5. [Opening a Pull Request](#opening-a-pull-request)
6. [Continuous Integration](#continuous-integration)
7. [Code Review](#code-review)
8. [Merging](#merging)
9. [Keeping Your Branch Up to Date](#keeping-your-branch-up-to-date)
10. [Best Practices](#best-practices)
11. [Quick Reference](#quick-reference)

## Workflow Overview

Direct pushes to `master` are not allowed. Every change goes through the same path:

1. Create a branch from an up-to-date `master`.
2. Commit your work and push the branch.
3. Open a pull request (PR) targeting `master`.
4. Wait for the automated checks (CI) to pass.
5. Get approval from the other contributor.
6. Squash and merge.

These rules are enforced by GitHub rulesets, so they cannot be bypassed by accident.

## Branch Naming

Branch names must match this format:

```
<type>/<short-description>
```

Allowed types: `feat`, `fix`, `docs`, `refactor`, `chore`.
The description must use lowercase letters, digits and hyphens only.

| Valid                    | Invalid                |
| ------------------------ | ---------------------- |
| `feat/map-parser`        | `Feature/MapParser`    |
| `fix/empty-input-crash`  | `fix_empty_input`      |
| `docs/update-readme`     | `my-branch`            |

Branches with invalid names are rejected when pushed.

## Commit Messages

We follow the [Conventional Commits](https://www.conventionalcommits.org/) style:

```
<type>: <short summary in the imperative mood>
```

Examples:

```
feat: add map parser
fix: handle empty lines in input file
docs: update installation instructions
refactor: split pathfinding into separate module
chore: bump flake8 version in CI
```

Guidelines:

- Keep the summary under about 72 characters.
- Use the imperative mood ("add", not "added" or "adds").
- Explain the *why* in the commit body when it is not obvious.

## Local Checks

CI runs `flake8` and `mypy`. Run both locally before pushing to avoid failed builds:

```bash
flake8 .
mypy . \
  --warn-return-any \
  --warn-unused-ignores \
  --ignore-missing-imports \
  --disallow-untyped-defs \
  --check-untyped-defs
```

The tool versions are pinned in `.github/workflows/ci.yml` to match the school environment. If you change them, update the workflow in the same PR.

## Opening a Pull Request

1. Push your branch:
   ```bash
   git push origin <your-branch>
   ```
2. Open a PR targeting `master` on GitHub.
3. Fill in every section of the PR template:
   - **What** the PR does and **why**.
   - **How to test** it.
   - The checklist.
   - If the PR touches code written by the other contributor, list the files and justify the change in the dedicated section.

Use a clear title following the same convention as commit messages (for example, `feat: add map parser`).

## Continuous Integration

Every PR triggers a GitHub Actions workflow (`.github/workflows/ci.yml`) with two jobs:

| Job      | Purpose                                      |
| -------- | -------------------------------------------- |
| `flake8` | Style and static lint checks                 |
| `mypy`   | Static type checking                         |

Both jobs are **required**: the merge button stays disabled until they pass.

If a job fails, open the failed run, read the log of the failing step, fix the issue locally, and push a new commit. CI re-runs automatically.

## Code Review

Every PR requires approval from the other contributor. The rules are:

- **One approval** is required, and authors cannot approve their own PRs.
- The other contributor is requested for review automatically (via `CODEOWNERS`).
- **New commits invalidate existing approvals**, so the reviewer always approves the final code.
- **All review conversations must be resolved** before merging.

As a reviewer:

- Read the **Files changed** tab and check which areas of the codebase are affected.
- Pay particular attention to changes in code you wrote. If a change is unexplained or unwanted, request changes and explain why.
- Be specific and constructive in comments, and ask when something is unclear.

As an author:

- Keep PRs small and focused so they are easy to review.
- Respond to comments and mark conversations as resolved once addressed.
- If you need to change the other contributor's code, explain why in the PR description. For larger changes, discuss it with them first.

## Merging

Once CI is green and the PR is approved, use **Squash and merge**. This keeps one commit per PR on `master`, and the branch is deleted automatically afterwards.

Then update your local copy:

```bash
git switch master
git pull origin master
```

## Keeping Your Branch Up to Date

The ruleset requires branches to be up to date with `master` before merging. If `master` has moved on, rebase your branch:

```bash
git fetch origin
git rebase origin/master
# resolve conflicts if any, then:
git push --force-with-lease
```

Use `--force-with-lease` only on your own working branches, never on `master`.

## Best Practices

- **Small PRs.** Aim for changes that can be reviewed in a few minutes.
- **One topic per PR.** Avoid mixing unrelated changes.
- **Sync often.** Pull from `master` regularly to prevent large conflicts.
- **Respect code ownership.** Do not modify the other contributor's work without notice.
- **Document decisions.** Use PR descriptions and comments to record why something was done.

## Quick Reference

```bash
git switch master && git pull origin master
git switch -c feat/my-change
# ... write code, commit ...
flake8 . && mypy .
git push -u origin feat/my-change
# open PR -> CI green -> review -> Squash and merge
```
