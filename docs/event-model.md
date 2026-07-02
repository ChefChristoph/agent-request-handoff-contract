# Event Model

Events provide an immutable timeline record.

## Required fields

```yaml
schema: arhc/event/0.1
event_id: evt-20260630-001
task_id: task-20260630-001
type: request-created
actor: research-agent
timestamp: 2026-06-30T14:30:00Z
summary: "Research agent requested approval to begin Nightfall live run."
```

## Optional link fields

```yaml
handoff_id: handoff-20260630-001
request_id: req-20260630-001
response_id: resp-20260630-001
pane_id: w4:pC
```

## Core event types

- `task-ingested`
- `task-transition`
- `handoff-created`
- `handoff-status-changed`
- `request-created`
- `request-updated`
- `response-recorded`
- `response-applied`
- `pane-spawned`
- `pane-focused`
- `agent-started`
- `agent-checkpoint`
- `agent-finished`
- `failed`
