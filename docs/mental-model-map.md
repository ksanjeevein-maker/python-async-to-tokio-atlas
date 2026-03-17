# Async runtime map

Use this map to explain the jump from a mental model of coroutines to one of owned futures, tasks, and coordination primitives.

```mermaid
flowchart LR
  A["asyncio habit"] --> B["Tokio runtime"]
  A --> C["spawn or join"]
  A --> D["channels"]
  A --> E["select and timeout"]
  C --> F["task ownership"]
  D --> G["backpressure"]
  E --> H["explicit cancellation"]
```
