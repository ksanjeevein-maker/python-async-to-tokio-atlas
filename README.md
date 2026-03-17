# Python Async to Tokio Atlas

A migration atlas for developers moving from `asyncio` to Tokio.

The important jump is from loosely shared coroutine state into runtime-aware ownership, explicit task composition, and deliberate cancellation behavior.

## What makes this repo more useful now

- A stronger learning path for self-study and onboarding
- A worked example that shows the migration or debugging move end to end
- A mental-model diagram for fast orientation
- A review checklist for code review or design review
- Portable agent files for Codex, Copilot, Cursor, and Antigravity

## Learning path

- Start with runtime and task composition: `join!`, `spawn`, and why not every future should be spawned.
- Then learn timeout and cancellation semantics with `select!` and abort handles.
- Move into channels and producer-consumer patterns.
- Finish by reviewing ownership and shared-state tradeoffs in real async service code.

## High-signal traps

- Assuming borrowed values can be moved into spawned tasks just because Python coroutines shared them fine.
- Using `spawn` for work that could stay inline and simpler.
- Treating timeout behavior as a wrapper detail instead of part of the API contract.
- Reaching for shared mutable state before considering channels and ownership transfer.

## Read this next

- Main portable guide: `AGENTS.md`
- Decision guide: `docs/decision-guide.md`
- Worked example: `examples/worked-example.md`
- Mental-model diagram: `docs/mental-model-map.md`
- Review checklist: `docs/review-checklist.md`
- Official references: `official-references.md`

## Agent formats

- Codex and generic portable guide: `AGENTS.md`
- Copilot repo instructions: `.github/copilot-instructions.md`
- Copilot skill: `.github/skills/python-async-tokio-atlas/`
- Cursor rule: `.cursor/rules/python-async-tokio-atlas.mdc`
- Antigravity-style rule: `.agent/rules/python-async-tokio-atlas.md`
- Antigravity-style skill: `.agent/skills/python-async-tokio-atlas/`
