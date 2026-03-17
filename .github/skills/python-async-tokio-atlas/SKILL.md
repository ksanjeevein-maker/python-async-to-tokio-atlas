---
name: python-async-tokio-atlas
description: A migration atlas for developers moving from `asyncio` to Tokio. It covers tasks, cancellation, coordination, channels, timeouts, and runtime-aware ownership patterns in Rust. Use when an agent needs a concise reference, migration guide, or side-by-side pattern library for this topic.
---

# Python Async to Tokio Atlas

Use this skill to answer the practical question, "what is the target-platform way to do the thing I already know?"

## Quick Start

- Read `references/concepts.md` for conceptual mapping and mindset shifts.
- Read `references/patterns.md` for concrete rewrite or debugging patterns.
- Read `references/official-links.md` when official docs or source repos are needed.

## Workflow

1. Identify the source-side habit or failure mode.
2. Translate the mental model before changing code.
3. Prefer native target-platform patterns.
4. Show a small example or checklist instead of a giant transliteration.
5. Call out the main watchouts clearly.

## Output

- Start with the target-side equivalent in one sentence.
- Explain the mental shift in plain language.
- Show a concise mapping, snippet, or checklist.
- Mention 1-3 watchouts.
- Add official links only when useful.

## Guardrails

- Do not assume borrowed data can live inside spawned tasks.
- Choose channels and synchronization primitives based on ownership and backpressure, not habit.
- Use `select!` and timeout primitives intentionally instead of burying cancellation behavior.
- Separate blocking work from async runtime threads.

## Extended references

- Read `references/decision-guide.md` when the user needs a migration path or sequence.
- Read `references/worked-example.md` when a concrete example would help.
- Read `references/review-checklist.md` when reviewing an implementation or plan.
