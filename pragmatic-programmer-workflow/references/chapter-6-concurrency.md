# Chapter 6. Concurrency

## Theme
Design for concurrent work without shared mutable state. Understand workflow, isolate state,
and use coordination patterns that reduce race conditions.

## Signals (when to apply)
- Random, hard-to-reproduce failures or flaky tests.
- Shared state across threads or processes.
- Performance bottlenecks due to sequential workflows.

## Tips
- Tip 56: Analyze Workflow to Improve Concurrency
- Tip 57: Shared State Is Incorrect State
- Tip 58: Random Failures Are Often Concurrency Issues
- Tip 59: Use Actors For Concurrency Without Shared State
- Tip 60: Use Blackboards to Coordinate Workflow

## Apply in code review
- Flag shared mutable state and unclear ownership.
- Look for blocking workflows that could be parallelized safely.
- Prefer message passing or actor-style concurrency when possible.

## Apply at task start
- Map the workflow and identify safe concurrency boundaries.
- Decide on a concurrency model (actors, queues, async IO, etc.).
- Plan for reproducible tests that can expose race conditions.

## Prompts to ask
- What state is shared, and can it be isolated or copied?
- Are intermittent failures likely caused by concurrency?
- What coordination pattern best fits the workflow?
