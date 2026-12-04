---
name: implement
description: Implement code for the IN PROGRESS plan, committing each logical unit and recording it in the plan.
disable-model-invocation: true
---

Implement code changes for the **IN PROGRESS** plan, creating logical git commits
for each unit of work.

Read `${CLAUDE_SKILL_DIR}/../../references/plan-tracking.md` for the plan
tracking, implementation unit, and commit conventions used below.

## Step 1: Find the Active Plan

Find and read the **IN PROGRESS** plan to understand what needs to be
implemented.

## Step 2: Plan Implementation Units

Break the plan into implementation units and add them to the plan file's
`## Commits` table.

## Step 3: Implement and Commit Each Unit

Implement and commit each unit, recording its hash in the plan file. Use these
prefixes:

- `feat:` for new features.
- `fix:` for bug fixes.
- `refactor:` for code restructuring.
- `docs:` for documentation changes.

## Step 4: Finalize

1. Update the plan file with any implementation details or deviations.
2. Change the status in the plan file to `Implemented`.

Note: Documentation drives code changes in this workflow, not the other way
around.
