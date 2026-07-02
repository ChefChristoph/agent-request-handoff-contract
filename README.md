# Agent Request & Handoff Contract (ARHC)

ARHC is a proposed open standard for how agents hand work to other agents and ask humans for input in a structured, renderable, auditable way.

It is designed for systems where:

- tasks live longer than a single prompt/response
- humans and agents meet inside dashboards, chats, terminals, or bots
- prompt handoff is a first-class workflow primitive
- approvals, checkbox selections, clarifications, and revisions need structure

## Why

Current agent systems are good at generating actions, but weak at standardizing handoff and human interaction.

Today, many systems still rely on:

- free-form chat replies
- ad hoc prompts
- renderer-specific UI logic
- one-off workflow glue

ARHC proposes a cleaner contract built around a few core objects:

1. **Task Card** — workflow state
2. **Handoff Packet** — executable agent context
3. **Request Object** — structured ask from system/agent to human
4. **Response Object** — structured human answer
5. **Event Object** — timeline/audit record

## Design goals

ARHC should be:

- vendor-neutral
- renderer-neutral
- human-readable
- machine-writable
- workflow-aware
- auditable
- suitable for long-running, interruptible work

## Status

This is an early draft standard (`0.1`).

It was first developed inside a local Herdr-based orchestrator dashboard, but the intent is broader: a reusable open contract for agent systems generally.

## Spec overview

- [Overview](docs/overview.md)
- [Handoff Packet](docs/handoff-packet.md)
- [Request Object](docs/request-object.md)
- [Response Object](docs/response-object.md)
- [Interaction Modes](docs/interaction-modes.md)
- [Event Model](docs/event-model.md)
- [Renderer Guidelines](docs/renderer-guidelines.md)

## Schemas

- `schemas/handoff.schema.json`
- `schemas/request.schema.json`
- `schemas/response.schema.json`
- `schemas/event.schema.json`

## Example scenarios

- `examples/nightfall/` — agent exploration with approval gates
- `examples/surgical/` — multi-select/checkbox human clarification flow

## Core idea

The key insight behind ARHC is simple:

> human input should not default to free-form chat.

Sometimes the right interaction is:

- approve / deny
- choose one option
- choose many options
- tick a checklist
- provide a revision note
- fill a mixed form

ARHC separates:

- **meaning** (the contract)
- **rendering** (terminal, web, chat, Telegram, etc.)

So the same request can be rendered as:

- buttons in a GUI
- checkboxes in a dashboard
- inline actions in a bot
- markdown fallbacks in a text-only environment

## Versioning

This repo uses semantic draft versioning for the spec itself.

Current version: **ARHC 0.1**

## License

CC0-1.0 Universal
