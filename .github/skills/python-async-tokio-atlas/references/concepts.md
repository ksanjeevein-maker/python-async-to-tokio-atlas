# Python Async to Tokio Concepts

## Runtime model

- Python habit: think in terms of one event loop plus coroutines.
- Tokio equivalent: think in terms of a runtime that schedules futures and enforces thread-safety constraints where needed.
- Mental shift: runtime choice and task boundaries are architectural decisions.
- Watchouts:
  - Async code that borrows local state casually may fail once spawned.
  - Blocking calls can poison runtime performance if left in hot paths.

## Task creation and coordination

- Python habit: use `asyncio.create_task` and `asyncio.gather`.
- Tokio equivalent: use `tokio::spawn`, `tokio::join!`, `tokio::try_join!`, or task sets.
- Mental shift: not every future needs to be spawned; sometimes direct joining is cleaner.
- Watchouts:
  - Spawned tasks usually require `Send` and `'static`.
  - Joining inline futures and spawning detached work are different design choices.

## Cancellation and timeouts

- Python habit: cancel tasks through handles and catch `CancelledError`.
- Tokio equivalent: shape cancellation with `select!`, dropped futures, abort handles, and timeout wrappers.
- Mental shift: cancellation is often encoded in control flow composition.
- Watchouts:
  - Dropping a future and aborting a spawned task are not the same thing.
  - Timeout behavior must be explicit in the API contract.
