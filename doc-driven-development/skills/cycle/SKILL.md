---
name: cycle
description: Run the full TDD cycle for the IN PROGRESS plan - implement tests, implement code, update docs, then review.
disable-model-invocation: true
---

Run the complete TDD implementation cycle for the **IN PROGRESS** plan. Each
phase follows the instructions of the matching skill in this plugin. Read each
skill file when its phase starts and carry out all of its steps.

| Phase | Instructions |
|-------|--------------|
| 1. Implement tests | `${CLAUDE_SKILL_DIR}/../implement-tests/SKILL.md` |
| 2. Implement code | `${CLAUDE_SKILL_DIR}/../implement/SKILL.md` |
| 3. Update documentation | `${CLAUDE_SKILL_DIR}/../update-docs/SKILL.md` |
| 4. Code review | `${CLAUDE_SKILL_DIR}/../review/SKILL.md` |

Before phase 1, find the active plan as described in
`${CLAUDE_SKILL_DIR}/../../references/plan-tracking.md`. If there is none, stop.

These skill files use `${CLAUDE_SKILL_DIR}` to locate their own reference files.
When reading them, resolve it to that skill's own directory (for example,
`${CLAUDE_SKILL_DIR}/../review` for the review agents).

## Notes

- Each phase builds on the previous; if any phase fails, stop and address the
  issue.
- Commits are created incrementally throughout the process.
- The plan file tracks all commits and serves as the source of truth.
- Documentation drives code changes in this workflow, not the other way around.
- Commits should be done in the developer's name, never Claude's.
