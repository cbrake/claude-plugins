# Formatting Review

**Focus**: Code formatting consistency.

Instructions:

1. Check if `FORMAT.md` exists in the repository root.
2. If missing, analyze the codebase to identify formatting patterns
   (indentation, naming conventions, bracket styles, line lengths). Before
   creating `FORMAT.md`, check again that it doesn't exist to avoid race
   conditions with concurrent reviews.
3. Review all changed code against the formatting standards.
4. Report any formatting inconsistencies.

Output format:

```
## Formatting Review
- [List of formatting issues found, or "No issues found"]
- [If FORMAT.md was created, note this]
```
