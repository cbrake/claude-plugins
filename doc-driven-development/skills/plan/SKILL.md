---
name: plan
description: Create an implementation plan from uncommitted documentation changes and make it the IN PROGRESS plan.
argument-hint: <description>
disable-model-invocation: true
---

Create a plan file named `plans/<current date>-$ARGUMENTS.md`. Replace spaces
with '-' in the filename.

Plan tracking conventions are in
`${CLAUDE_SKILL_DIR}/../../references/plan-tracking.md`. Read it first.

If a plan in `plans/plans.md` is marked **IN PROGRESS**, ask the user whether to
update that plan or start a new one.

Then switch to plan mode and create a plan for coding the current changes and
untracked files (start with `git diff` and `git status`) described in the
README.md and other documentation files. Note, in this phase, we are using
documentation to drive the code, not the other way around. When the plan is
complete, write it to the plan file.

The documentation may be written in past tense as if the feature already exists.
Assume any changes that have not been committed have not been implemented yet,
even though they are described as already implemented. This is a side effect of
documentation driven development.

## Plan Tracking

After the plan is finalized, update `plans/plans.md`:

1. Capture the current commit hash using `git rev-parse --short HEAD`.
2. If `plans/plans.md` does not exist, create it with the table header.
3. Change any existing **IN PROGRESS** plan to **Paused**.
4. Add the new plan marked as **IN PROGRESS** with the commit hash in the
   "Started At" column.
5. Commit the plan to git.
