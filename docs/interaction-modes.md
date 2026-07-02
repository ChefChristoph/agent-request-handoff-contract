# Interaction Modes

Interaction modes define **how** a request should be rendered.

## Standard modes

- `approve-deny`
- `choose-one`
- `choose-many`
- `checklist`
- `free-text`
- `form`
- `inform-only`

## Semantics

### approve-deny
Binary or ternary gate (`approve`, `deny`, optionally `revise`).

### choose-one
Exactly one choice. Radio-button semantics.

### choose-many
Zero or more valid choices, optionally constrained by `min_select` / `max_select`. Checkbox semantics.

### checklist
Tick required items to confirm process readiness or completion.

### free-text
Open human-written response.

### form
Mixed typed fields (text, choice, checkbox, note).

### inform-only
No response required.

## Constraint fields

```yaml
min_select: 1
max_select: 3
allow_other: false
requires_comment: false
requires_comment_on:
  - deny
  - revise
default_options:
  - safe-mode
```

## Example: surgical multi-select

```yaml
interaction_mode: choose-many
options:
  - id: sterile-field
    label: Maintain sterile field
  - id: time-critical
    label: Time-critical procedure
  - id: assistant-needed
    label: Requires assistant
  - id: imaging
    label: Imaging required
min_select: 1
max_select: 4
```
