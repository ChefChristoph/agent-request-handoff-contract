# Request Object

The request object is how an agent or orchestrator asks a human for input.

## Required fields

```yaml
schema: arhc/request/0.1
request_id: req-20260630-001
task_id: task-20260630-001
handoff_id: handoff-20260630-001
agent: research-agent
request_type: approval
interaction_mode: approve-deny
title: "Begin live exploration?"
question: "Should I begin the live Nightfall run?"
status: open
created_at: 2026-06-30T14:30:00Z
```

## Recommended fields

```yaml
context: "Planning is complete; next step enters live interaction."
options:
  - id: approve
    label: Approve
  - id: deny
    label: Deny
  - id: revise
    label: Revise
recommended_option: approve
risk_level: medium
blocking: true
human_required: true
pane_id: w4:pC
handover_path: Brain/kanban/handover/20260630-181147-nightfall-scout-test.md
expires_at: null
updated_at: 2026-06-30T14:30:00Z
```

## Required semantic questions

Every request should answer:

1. Who is asking?
2. What do they want?
3. Why now?
4. What are the options?
5. What happens if the human does nothing?

## Standard request types

- `approval`
- `deny-check`
- `clarify`
- `choose-one`
- `choose-many`
- `checklist`
- `revise-handover`
- `inform-only`
- `interrupt-needed`
- `risk-acceptance`
- `retry-decision`
