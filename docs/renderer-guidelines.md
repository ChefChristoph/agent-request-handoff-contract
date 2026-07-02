# Renderer Guidelines

ARHC is renderer-neutral.

The contract should preserve semantics across:

- terminal dashboards
- web apps
- chat UIs
- Telegram / bot interfaces
- markdown fallback views

## Rules

1. Preserve `interaction_mode`
2. Preserve allowed options
3. Preserve validation constraints
4. Preserve risk / blocking semantics
5. Preserve request/response linkage
6. Preserve event generation

## Examples

### choose-one
- terminal: single highlighted choice list
- web: radio buttons
- bot: inline buttons

### choose-many
- terminal: checkboxes
- web: checkbox group
- markdown fallback: checklist-like selection syntax

### approve-deny
- terminal: hotkeys
- web: buttons
- bot: inline actions

## Important principle

Renderer differences must not change workflow meaning.
