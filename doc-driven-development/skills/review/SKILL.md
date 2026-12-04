---
name: review
description: Multi-agent code review of all changes since the IN PROGRESS plan started; appends findings to the plan, commits, and asks whether the plan is complete.
disable-model-invocation: true
---

Perform a comprehensive code review of the changes for the **IN PROGRESS** plan
using specialized review agents.

## Step 1: Gather Context

First, verify the current directory is a git repository. If not, inform the user
and exit.

Find the **IN PROGRESS** plan and its starting commit hash as described in
`${CLAUDE_SKILL_DIR}/../../references/plan-tracking.md`. Run `git diff` against
that hash to see what has changed. Also check whether a `FORMAT.md` file exists
in the repository root.

## Step 2: Launch Review Agents

Each file in `${CLAUDE_SKILL_DIR}/references/agents/` defines one review agent:

- `formatting.md`
- `architecture.md`
- `documentation.md`
- `bugs.md`
- `clarity.md`
- `comments.md`

Spawn one agent per file **in parallel**. Give each agent the full contents of
its file, the starting hash to diff against, and the path to the **IN PROGRESS**
plan file. Each agent returns its findings in the output format its file
defines.

## Step 3: Consolidate Results

After all agents complete, append all review output to the **IN PROGRESS** plan
file under a `## Review (<current-date>)` heading. Include:

1. A summary of issues found per category.
2. All agent outputs in full.
3. Any critical issues requiring immediate attention, highlighted.
4. A note if `FORMAT.md` was auto-generated.

## Step 4: Commit

Commit with a message summarizing what was implemented and the key review
findings. Commits are made in the developer's name, never Claude's.

## Step 5: Completion Decision

1. Display a summary of what was implemented vs what remains in the plan.
2. Ask the user if the plan should be:
   - **Completed** - Mark the plan as Completed in `plans/plans.md`
     (implementation is done).
   - **Continue** - Keep the plan as **IN PROGRESS** for further iteration.

If Completed is selected, update `plans/plans.md` to change the plan status from
**IN PROGRESS** to Completed.
