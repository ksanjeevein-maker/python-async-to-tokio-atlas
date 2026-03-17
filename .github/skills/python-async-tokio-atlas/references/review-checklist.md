# Python Async to Tokio Atlas Review Checklist

Use this checklist during code review, design review, or migration planning.

- Is each future spawned only when detachment or parallel scheduling is actually needed?
- Are cancellation and timeout semantics obvious from the code?
- Do channels match the communication pattern and backpressure needs?
- Is blocking work kept away from runtime threads?
- Would a Python developer understand what had to change and why?
