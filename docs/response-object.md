# Response Object

The response object records the human answer back into the system.

## Required fields

```yaml
schema: arhc/response/0.1
response_id: resp-20260630-001
request_id: req-20260630-001
task_id: task-20260630-001
decision: approve
created_at: 2026-06-30T14:31:00Z
```

## Recommended fields

```yaml
handoff_id: handoff-20260630-001
human: christoph
selected_option: approve
selected_options: []
comment: "Proceed in read-only mode."
```

## Standard decisions

- `approve`
- `deny`
- `revise`
- `choose`
- `defer`
- `cancel`

## Rule

Every response must link back to exactly one request.
