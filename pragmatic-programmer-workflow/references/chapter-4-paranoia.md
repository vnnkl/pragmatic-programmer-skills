# Chapter 4. Pragmatic Paranoia

## Theme
Design for failure. Define contracts, detect errors early, and keep control over risk
by taking small steps and avoiding overconfident prediction.

## Signals (when to apply)
- Complex error handling or unclear invariants.
- Code paths that assume "this can't happen."
- Big-bang changes planned without checkpoints.

## Tips
- Tip 37: Design with Contracts
- Tip 38: Crash Early
- Tip 39: Use Assertions to Prevent the Impossible
- Tip 40: Finish What You Start
- Tip 41: Act Locally
- Tip 42: Take Small Steps--Always
- Tip 43: Avoid Fortune-Telling

## Apply in code review
- Verify preconditions, postconditions, and invariants are explicit.
- Prefer early failures that are easy to diagnose.
- Push for smaller, safer steps rather than large speculative changes.

## Apply at task start
- Define contracts between components (inputs, outputs, error modes).
- Choose error handling and rollback strategy up front.
- Plan checkpoints that prove progress and reduce risk.

## Prompts to ask
- What must always be true at this boundary?
- What is the safest failure mode if something goes wrong?
- What small step could validate the risky part first?
