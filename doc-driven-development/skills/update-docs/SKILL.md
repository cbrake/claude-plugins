---
name: update-docs
description: Update README, CLAUDE.md, CHANGELOG.md, and the IN PROGRESS plan to match code changes. Use after writing or changing code when the documentation needs to catch up, or when the user asks to update docs or the changelog.
---

Update any relevant documentation to accurately reflect the code changes. If
`plans/plans.md` has an **IN PROGRESS** plan, review changes since its starting
hash (see `${CLAUDE_SKILL_DIR}/../../references/plan-tracking.md`). Otherwise,
review uncommitted changes with `git diff` and `git status`.

## Documentation Guidelines

- Be concise. AI tends to generate very verbose/wordy documentation. Don't do
  that.
- Don't add trivial examples that users can easily figure out.
- Avoid duplicated information when possible.
- The first word in a list item should always be capitalized.
- Sentences (or close to it) in a list should always end with a period.

## Project Documentation

- Update `CLAUDE.md` with any architectural or technical details.
- Update `README.md` if user-facing behavior changed.

## Changelog

Update `CHANGELOG.md` to describe changes as benefits to the user. It should not
include technical details of the change - that is what `git log` is for.

## Plan File

If there is an **IN PROGRESS** plan, review all changes since its starting hash
and make sure the plan accurately reflects them. The plan should document:

- What was implemented.
- Technical decisions and their rationale.
- Any deviations from the original plan.

Do not add excessive examples to the plan file.
