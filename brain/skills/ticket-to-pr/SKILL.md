---
name: ticket-to-pr
description: Workflow for implementing a ticket and delivering it as a pull request. Use when picking up a Linear ticket, planning or splitting a task, committing, pushing, or opening a PR on GitHub.
---

# From ticket to pull request

Every piece of work starts as a Linear ticket and ends as a GitHub pull request. One ticket, one PR.

## Steps

1. **Read the ticket in Linear.** If the work has no ticket, create one first.
2. **Estimate the size.** If the change will touch more than 15 to 20 files, split it before writing code (see below).
3. **Branch** from the default branch, with the ticket id in the branch name.
4. **Implement with TDD**, following the `testing` skill.
5. **Run lint and the full test suite locally** before every push. Fix every failure; do not push red.
6. **Check the data cleaner** (see below).
7. **Push to GitHub and open the PR** using the format below.
8. **Watch CI on GitHub.** The work is not done until CI and any quality checks (coverage, static analysis, security scan) are green. Fix failures on the same branch.

## PR size limit

A PR must not exceed 15 to 20 changed files. Aim for 15; treat 20 as the ceiling.

When a feature needs more:

- **Split the PR** into a sequence that each stand alone, for example migration and model, then service and its tests, then UI.
- **Or split the ticket** in Linear into smaller tickets, each with its own PR.

Each part must leave the default branch working and its tests passing.

## Data cleaner

Check whether the project has a cleaner: a component that scrubs or anonymizes database data. If it does, any ticket that adds or changes a table or column must update the cleaner in the same PR, so new data is never left uncleaned.

## PR format

```markdown
## Ticket
<Linear ticket id and link>

## What
<What changed, in two or three sentences>

## Why
<The problem this solves>

## How to test (QA)
1. <Step a reviewer performs>
2. <Step>

Expected: <what they should see>

## Checklist
- [ ] Unit tests added
- [ ] Integration tests added
- [ ] Lint passes
- [ ] CI green
- [ ] 20 files or fewer
- [ ] Data cleaner updated (or not applicable)
```

The QA section is written so someone who did not write the code can verify the behavior by following the steps. Add screenshots for UI changes.
