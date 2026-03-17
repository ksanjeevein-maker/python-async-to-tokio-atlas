# Python Async to Tokio Atlas Codex and Agent Guide

Use this repository when a task involves:

- rewriting async Python services into Rust
- teaching teams what `create_task`, `gather`, and queues become in Tokio
- reviewing cancellation, timeout, and channel design in new Rust services
- mapping async HTTP and background worker code into Rust runtime patterns

## Preferred workflow

1. Identify the source habit, framework concept, or failure mode first.
2. Translate the mental model before jumping to code.
3. Use the local skill references instead of inventing mappings from memory.
4. Prefer native target-platform patterns over transliteration.
5. Add official links when the user wants citations or deeper study.

## Primary local references

- Skill entrypoint: `.github/skills/python-async-tokio-atlas/SKILL.md`
- Antigravity-style skill entrypoint: `.agent/skills/python-async-tokio-atlas/SKILL.md`
- Concept mappings: `.github/skills/python-async-tokio-atlas/references/concepts.md`
- Rewrite patterns: `.github/skills/python-async-tokio-atlas/references/patterns.md`
- Official links: `.github/skills/python-async-tokio-atlas/references/official-links.md`
- Human reference pack: `official-references.md`

## Output shape

- Start with the target-side equivalent in one sentence.
- Explain the mental shift in plain language.
- Show a concise mapping, pattern, or checklist.
- Call out 1-3 practical watchouts.
- Add official links only when useful.

## Guardrails

- Do not assume borrowed data can live inside spawned tasks.
- Choose channels and synchronization primitives based on ownership and backpressure, not habit.
- Use `select!` and timeout primitives intentionally instead of burying cancellation behavior.
- Separate blocking work from async runtime threads.

## Source preference

1. Official docs
2. Official organization repos
3. Local reference files in this repository
