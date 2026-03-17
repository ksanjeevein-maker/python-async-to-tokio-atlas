# Python Async to Tokio Atlas

A migration atlas for developers moving from `asyncio` to Tokio. It covers tasks, cancellation, coordination, channels, timeouts, and runtime-aware ownership patterns in Rust.

Async feels similar on the surface, but task spawning, cancellation, and shared state behave very differently once Rust's ownership model joins the conversation.

## Best use

- rewriting async Python services into Rust
- teaching teams what `create_task`, `gather`, and queues become in Tokio
- reviewing cancellation, timeout, and channel design in new Rust services
- mapping async HTTP and background worker code into Rust runtime patterns

## Core topics

- event loop vs runtime thinking
- task creation, joining, and structured coordination
- timeouts, cancellation, and `select!`
- channels and shared state
- runtime-safe ownership for spawned work

## Questions this pack should answer well

- What replaces `asyncio.gather` in Tokio?
- How should I port `asyncio.Queue` workers?
- What is the right way to express timeouts and cancellation?
- Why does data that worked fine in Python stop compiling after `tokio::spawn`?

## When not to use this pack

- low-level scheduler implementation details
- non-Tokio runtimes such as async-std or smol
- CPU-bound parallelism unrelated to async I/O

## Agent formats

- Codex and generic portable guide: `AGENTS.md`
- Copilot repo instructions: `.github/copilot-instructions.md`
- Copilot skill: `.github/skills/python-async-tokio-atlas/`
- Cursor rule: `.cursor/rules/python-async-tokio-atlas.mdc`
- Antigravity-style rule: `.agent/rules/python-async-tokio-atlas.md`
- Antigravity-style skill: `.agent/skills/python-async-tokio-atlas/`

## Source policy

- Prefer official framework and library docs first.
- Prefer official GitHub org repos second.
- Re-check official docs when framework behavior may have changed.
