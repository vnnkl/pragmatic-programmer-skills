# Chapter 2. A Pragmatic Approach

## Theme
Design for change: reduce duplication, avoid coupling, learn quickly with prototypes,
and keep plans anchored to code reality.

## Signals (when to apply)
- You see duplicated logic or multiple sources of truth.
- Components are tightly coupled or hard to change safely.
- Requirements are uncertain or technology is new.
- Estimates keep drifting because reality is hidden.

## Tips
- Tip 14: Good Design Is Easier to Change Than Bad Design
- Tip 15: DRY--Don't Repeat Yourself
- Tip 16: Make It Easy to Reuse
- Tip 17: Eliminate Effects Between Unrelated Things
- Tip 18: There Are No Final Decisions
- Tip 19: Forgo Following Fads
- Tip 20: Use Tracer Bullets to Find the Target
- Tip 21: Prototype to Learn
- Tip 22: Program Close to the Problem Domain
- Tip 23: Estimate to Avoid Surprises
- Tip 24: Iterate the Schedule with the Code

## Apply in code review
- Identify duplicated logic and centralize it.
- Look for hidden coupling (shared globals, leaky abstractions, side effects).
- Prefer incremental slices that validate architecture or risky integrations.

## Apply at task start
- Choose a tracer-bullet slice to prove end-to-end viability.
- Prototype to answer unknowns (performance, feasibility, UX clarity).
- Update estimates based on what the code reveals, not assumptions.

## Prompts to ask
- Where is knowledge duplicated, and what is the single source of truth?
- What small vertical slice would validate the approach fastest?
- Are we chasing a fad rather than solving a concrete problem?
