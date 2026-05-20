---
description: Execute the implementation plan by processing all tasks in tasks.md, following Porto workflow conventions.
---

## User Input

```text
$ARGUMENTS
```

## Porto Workflow Rules

- **Jira sync happens exclusively via hooks.** Never call any Jira MCP tool (`jira_transition_issue`, `jira_update_issue`, `jira_add_comment`, `jira_create_issue`, etc.) during this command. Files like `jira-mapping.json` are read-only reference context.
- Status transitions are handled automatically by the `after_implement` hook configured in `.specify/extensions.yml`.

## Outline

1. Read `.specify/feature.json` to get the feature directory path.

2. **Load context**: `.specify/memory/constitution.md` and `<feature_directory>/spec.md` and `<feature_directory>/plan.md` and `<feature_directory>/tasks.md`.

3. **Execute tasks** in order:
   - Complete each task before moving to the next
   - Mark completed tasks by changing `- [ ]` to `- [x]` in `<feature_directory>/tasks.md`
   - Halt on failure and report the issue

4. **Validate**: Verify all tasks are completed and the implementation matches the spec.

---
