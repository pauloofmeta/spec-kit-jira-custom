---
description: Convert existing tasks into Jira issues using Porto hierarchy — Epic → Stories with INVEST ACs → Sub-tasks, with automatic story workflow transitions.
tools:
  - "mcp-atlassian/jira_create_issue"
  - "mcp-atlassian/jira_update_issue"
  - "mcp-atlassian/jira_search"
  - "mcp-atlassian/jira_get_issue"
  - "mcp-atlassian/jira_get_transitions"
  - "mcp-atlassian/jira_transition_issue"
  - "mcp-atlassian/jira_create_issue_link"
---

## User Input

```text
$ARGUMENTS
```

Accepts optional `--spec <name>` to target a specific spec.

## Pre-Execution Hooks

Check if `.specify/extensions.yml` exists. If it does, look for entries under `hooks.before_taskstoissues`:

- Skip hooks where `enabled: false`
- For each remaining hook:
  - **Optional** (`optional: true`): display prompt and command, do not auto-execute
  - **Mandatory** (`optional: false`): output `EXECUTE_COMMAND: {command}` and wait for result before proceeding

## Outline

This command implements the behavior of `speckit.porto-jira.specstoissues` from the `porto-jira` extension. It creates a rich Jira hierarchy (Epic → Stories → Sub-tasks) using content from `spec.md` and `tasks.md`, including INVEST acceptance criteria extracted from each User Story, and runs the configured story workflow transitions after creation.

### 1. Detect spec and load configuration

Detect the target spec in priority order:
1. `--spec <name>` argument
2. Current git branch name (`git branch --show-current`)
3. Current directory name
4. Single spec available under `specs/`

Load `.specify/extensions/porto-jira/porto-jira-config.yml`. If not found, show an error with the expected path and stop.

Extract from config:
- `mcp_server` (e.g. `mcp-atlassian`)
- `project.key`
- `hierarchy.*` (issue types and relationships)
- `defaults.*` (labels per level)
- `workflow.story_creation_transitions`
- `workflow.fallback_to_sequence`

### 2. Parse spec.md — extract full User Stories

Read `specs/<spec-name>/spec.md` and extract each User Story with its full content:

- **Title** (e.g. "US-01: User Authentication")
- **Narrative**: As [role], I want [action], so that [goal]
- **Acceptance criteria**: INVEST-formatted list (each prefixed AC-N)
- **Business rules**: extracted rules (if present)
- **Definition of Done**: completion criteria (if present)

Build an internal map:
```
{
  "US-01": {
    "title": "...",
    "narrative": "As ..., I want ..., so that ...",
    "criteria": ["AC-1: ...", "AC-2: ..."],
    "rules": ["RN-1: ..."],
    "dod": ["..."]
  }
}
```

**Phase → User Story matching strategy:**
- Phase N exists and US-N exists → use US-N
- Phase title contains keywords from a US title → use that US
- Otherwise → use the N-th User Story in order of appearance

### 3. Parse tasks.md — extract phases and tasks

Read `specs/<spec-name>/tasks.md` and extract:
- Phases (`## Phase N: <title>`)
- Tasks per phase with ID, description, and current status (`[ ]`, `[x]`, `[~]`)

### 4. Check for existing mapping

Check if `specs/<spec-name>/jira-mapping.json` exists.

If it does, ask the user:
- **[S] Skip existing** — only create missing issues (recommended)
- **[R] Recreate all** — will produce duplicates in Jira, use with caution
- **[A] Abort** — stop without doing anything

### 5. Create Epic from spec.md

Create Epic using `jira_create_issue`:
- `project_key`: from config
- `issue_type`: `hierarchy.epic_type`
- `summary`: first H1 heading from spec.md
- `description`: full spec.md content in Markdown
- `labels`: `defaults.epic.labels`

Save the returned key as `epic_key`. Display: `✅ Epic created: <key> — <title>`

### 6. For each Phase: create Story with rich description

**6.1. Build Story description** combining the matching User Story (step 2) and task list:

```markdown
## Context

{narrative: "As [role], I want [action], so that [goal]"}

## Acceptance Criteria

- AC-1: ...
- AC-2: ...

## Business Rules

- RN-1: ...
(omit section if none)

## Definition of Done

- ...
(omit section if none)

## Implementation Tasks

- T001: Description
- T002: Description
```

**6.2. Create Story** using `jira_create_issue`:
- `project_key`: from config
- `issue_type`: `hierarchy.story_type`
- `summary`: Phase title (e.g. "Phase 1: User Authentication")
- `description`: description built in 6.1
- `labels`: `defaults.story.labels`

Link to Epic using `jira_create_issue_link` with `hierarchy.relationships.epic_story`.

**6.3. Run story creation transitions**

For each transition in `workflow.story_creation_transitions` (e.g. `["Refiner", "Tec Refiner", "Ready To Dev"]`):
1. Call `jira_get_transitions` to get available transitions
2. Find the transition by name (case-insensitive)
3. If found → call `jira_transition_issue`
4. If not found and `fallback_to_sequence: true` → log warning, continue to next
5. If not found and `fallback_to_sequence: false` → log error, stop sequence for this Story

Display: `✅ <story_key> — Phase N: <title> → Ready To Dev`

### 7. Create Sub-tasks (if task_type is not empty/none)

If `hierarchy.task_type` is not `""` or `"none"`, for each task in each Phase:

Create issue using `jira_create_issue`:
- `project_key`: from config
- `issue_type`: `hierarchy.task_type`
- `summary`: `<task_id>: <description>` (e.g. "T001: Implement login endpoint")
- `labels`: `defaults.task.labels`
- `additional_fields`: `{"parent": "<story_key>"}`

### 8. Save jira-mapping.json

Save the complete mapping to `specs/<spec-name>/jira-mapping.json`:

```json
{
  "spec": "<spec-name>",
  "created_at": "<ISO 8601 timestamp>",
  "epic": { "key": "...", "summary": "..." },
  "stories": {
    "Phase 1": { "key": "...", "summary": "...", "final_status": "Ready To Dev" }
  },
  "tasks": {
    "T001": { "key": "...", "summary": "...", "phase": "Phase 1" }
  }
}
```

### 9. Display summary

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Porto — Jira hierarchy created
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Epic:    <key> — <title>
Stories: N created → Ready To Dev
Tasks:   N sub-tasks created

<story_key> — Phase 1: <title> → Ready To Dev
  <task_key>  T001: <description>
  ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Post-Execution Hooks

Check if `.specify/extensions.yml` exists. If it does, look for entries under `hooks.after_taskstoissues`:

- Skip hooks where `enabled: false`
- For each remaining hook:
  - **Optional** (`optional: true`): display prompt and command, do not auto-execute
  - **Mandatory** (`optional: false`): output `EXECUTE_COMMAND: {command}` and execute
