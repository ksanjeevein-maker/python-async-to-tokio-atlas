# Worked example: queue worker to Tokio channel pipeline

This example maps an `asyncio.Queue` worker pattern into Tokio's `mpsc` channel and a spawned task model.

## asyncio

```python
queue = asyncio.Queue()

async def worker():
    while True:
        item = await queue.get()
        await handle(item)
        queue.task_done()
```

## Tokio

```rust
let (tx, mut rx) = tokio::sync::mpsc::channel(128);

let handle = tokio::spawn(async move {
    while let Some(item) = rx.recv().await {
        handle_item(item).await;
    }
});
```

## What to notice

- Backpressure is explicit in the channel capacity.
- Task lifetime and ownership are part of the design, not hidden runtime behavior.
- The worker loop becomes easier to reason about in failure and shutdown scenarios.
