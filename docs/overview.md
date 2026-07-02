# Overview

ARHC defines a common contract for human-agent collaboration in long-running workflows.

It is built around five objects:

| Object | Purpose |
|---|---|
| Task Card | workflow anchor |
| Handoff Packet | executable context |
| Request | structured ask |
| Response | structured answer |
| Event | immutable timeline record |

## Principles

1. **Cards track state**
2. **Handoffs carry executable context**
3. **Requests express interaction semantics**
4. **Responses are structured, not implied**
5. **Events make the system inspectable**

## Typical flow

```text
task created
  -> handoff drafted
  -> agent executes
  -> agent creates request
  -> human responds
  -> system applies response
  -> task continues / finishes
```

## Renderer neutrality

ARHC does not prescribe UI. It only prescribes semantics.

The same request can be rendered in:

- terminal dashboards
- Claude-style UIs
- OpenCode-like systems
- Telegram bots
- web apps
- markdown fallback views
