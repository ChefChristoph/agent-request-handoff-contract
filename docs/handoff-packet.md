# Handoff Packet

The handoff packet is the executable bridge between workflow state and agent execution.

## Required fields

```yaml
schema: arhc/handoff/0.1
handoff_id: handoff-20260630-001
task_id: task-20260630-001
title: "Nightfall Scout Test"
target_agent: research-agent
status: draft
created_at: 2026-06-30T14:11:47Z
updated_at: 2026-06-30T14:11:47Z
```

## Recommended fields

```yaml
priority: medium
risk_level: medium
blocking: false
origin:
  type: inbox
  path: Brain/inbox/2026-06-30-nightfall-scout-test.md
context_refs:
  - Knowledge/nightfall-mud
success_criteria:
  - produce a safe exploration plan
constraints:
  - avoid irreversible actions
execution:
  pane_id: null
  workspace_id: null
  tab_id: null
```

## Status values

- `draft`
- `approved`
- `running`
- `blocked`
- `failed`
- `complete`
- `stale`

## Suggested markdown body

- Mission
- Prompt Draft
- Success Criteria
- Constraints
- Context References
- Human Notes
- Agent Notes
