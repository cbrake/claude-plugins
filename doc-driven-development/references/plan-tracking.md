# Plan Tracking

Shared conventions for the doc-driven-development skills.

## Plan Index (`plans/plans.md`)

```markdown
# Plans

| Plan | Status | Started At |
|------|--------|------------|
| 2026-01-17-new-feature.md | **IN PROGRESS** | abc1234 |
| 2026-01-16-paused-feature.md | **Paused** | def5678 |
| 2026-01-15-old-feature.md | Completed | 9012345 |
```

- **IN PROGRESS** marks the active plan. Only one plan is active at a time.
- **Paused** marks a plan interrupted when a new plan started.
- Completed marks a plan that is fully implemented and reviewed.
- The "Started At" column holds `git rev-parse --short HEAD` from when the plan
  was created. Diff against it to see all changes made for the plan.

## Finding the Active Plan

1. Read `plans/plans.md` and find the plan marked **IN PROGRESS**.
2. If none exists, tell the user and suggest running `/plan` first, then stop.
3. Read the plan file (`plans/<name>.md`) and note its starting hash.

## Implementation Units

Break the plan into logical units. Each unit should be:

- A single function, method, or component.
- A cohesive set of related changes.
- Small enough to understand in one commit.

Track the units in the plan file's `## Commits` table before starting, so it
shows what remains.

## Committing Each Unit

For each unit:

1. Make the changes for that unit.
2. Stage them with `git add`.
3. Commit using conventional commit format (`feat:`, `fix:`, `refactor:`,
   `docs:`, `test:`). Commits are made in the developer's name, never Claude's.
4. Capture the hash with `git rev-parse --short HEAD`.
5. Record it in the plan file's `## Commits` table:

```markdown
## Commits

| Hash | Description | Status |
|------|-------------|--------|
| abc1234 | feat: add user authentication module | Implemented |
| def5678 | feat: add login form component | Not Implemented |
```
