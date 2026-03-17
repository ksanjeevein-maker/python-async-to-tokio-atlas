# Python Async to Tokio Atlas Decision Guide

Use this when you need to choose the next move instead of reading every reference front to back.

## When to use this guide

- Use it when the user is blocked by one of these traps: Assuming borrowed values can be moved into spawned tasks just because Python coroutines shared them fine., Using `spawn` for work that could stay inline and simpler..
- Use it when you need to decide the order of migration work, not just the target syntax.
- Use it when you need a short review path before shipping or approving code.

## Recommended sequence

### Step 1: Orient

- Focus: Start with runtime and task composition: `join!`, `spawn`, and why not every future should be spawned.
- Exit check: Is each future spawned only when detachment or parallel scheduling is actually needed?

### Step 2: Translate

- Focus: Then learn timeout and cancellation semantics with `select!` and abort handles.
- Exit check: Are cancellation and timeout semantics obvious from the code?

### Step 3: Implement

- Focus: Move into channels and producer-consumer patterns.
- Exit check: Do channels match the communication pattern and backpressure needs?

### Step 4: Harden

- Focus: Finish by reviewing ownership and shared-state tradeoffs in real async service code.
- Exit check: Is blocking work kept away from runtime threads?

## If the user is stuck, choose this next move

- If they are porting line by line, redirect to the mental model in `docs/mental-model-map.md` and call out: Reaching for shared mutable state before considering channels and ownership transfer.
- If they need proof, show `examples/worked-example.md` and explain what changed structurally.
- If they are ready to merge or publish, run the checklist in `docs/review-checklist.md`.

## Escalate when

- The implementation still violates this review check: Would a Python developer understand what had to change and why?
- The chosen approach depends on preserving a source-side habit that keeps causing trouble: Assuming borrowed values can be moved into spawned tasks just because Python coroutines shared them fine.
