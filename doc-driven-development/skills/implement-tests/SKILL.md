---
name: implement-tests
description: Write tests for the IN PROGRESS plan (TDD), committing each logical unit and recording it in the plan.
disable-model-invocation: true
---

Implement tests for the **IN PROGRESS** plan, creating logical git commits for
each unit of work.

Read `${CLAUDE_SKILL_DIR}/../../references/plan-tracking.md` for the plan
tracking, implementation unit, and commit conventions used below.

## Step 1: Find the Active Plan

Find and read the **IN PROGRESS** plan to understand what tests are needed.

## Step 2: Plan Test Units

Break the plan into test units and add them to the plan file's `## Commits`
table (create or edit it).

## Step 3: Implement and Commit Each Unit

Write and commit the tests for each unit, recording its hash in the plan file.
Use these prefixes:

- `test:` for new tests.
- `test: fix` for fixing broken tests.

## Step 4: Finalize

Update the plan file with any test implementation details. Keep the plan status
as **IN PROGRESS** (tests alone don't complete a plan).

Note: Documentation drives test code changes in this workflow, not the other way
around.
