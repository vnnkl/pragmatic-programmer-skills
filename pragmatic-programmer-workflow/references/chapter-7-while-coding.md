# Chapter 7. While You Are Coding

## Theme
Stay deliberate in the code. Manage complexity, design for testability, protect security,
and keep naming and structure clear.

## Signals (when to apply)
- Code is getting harder to understand or change.
- Performance or algorithmic complexity is uncertain.
- Tests are brittle, slow, or missing.
- Security concerns are not addressed early.

## Tips
- Tip 61: Listen to Your Inner Lizard
- Tip 62: Don't Program by Coincidence
- Tip 63: Estimate the Order of Your Algorithms
- Tip 64: Test Your Estimates
- Tip 65: Refactor Early, Refactor Often
- Tip 66: Testing Is Not About Finding Bugs
- Tip 67: A Test Is the First User of Your Code
- Tip 68: Build End-to-End, Not Top-Down or Bottom Up
- Tip 69: Design to Test
- Tip 70: Test Your Software, or Your Users Will
- Tip 71: Use Property-Based Tests to Validate Your Assumptions
- Tip 72: Keep It Simple and Minimize Attack Surfaces
- Tip 73: Apply Security Patches Quickly
- Tip 74: Name Well; Rename When Needed

## Apply in code review
- Ask for explanations of non-obvious logic and complexity.
- Flag code that is hard to test or refactor.
- Encourage end-to-end test coverage for key flows.
- Call out security risks and outdated dependencies.

## Apply at task start
- Identify performance risks and plan measurement.
- Decide test strategy before writing complex logic.
- Plan naming and refactoring checkpoints.

## Prompts to ask
- Can we explain this behavior and its complexity clearly?
- How will we test this without fragile setup?
- What security risk exists, and how will we reduce it?
