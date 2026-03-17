# Python Async to Tokio Patterns

## Parallel work

Python:

```python
results = await asyncio.gather(task_a(), task_b())
```

Tokio:

```rust
let (a, b) = tokio::join!(task_a(), task_b());
```

## Spawn background work

Python:

```python
task = asyncio.create_task(run_worker())
```

Tokio:

```rust
let handle = tokio::spawn(run_worker());
```

## Timeout around an async operation

Python:

```python
result = await asyncio.wait_for(fetch(), timeout=2)
```

Tokio:

```rust
let result = tokio::time::timeout(Duration::from_secs(2), fetch()).await;
```
