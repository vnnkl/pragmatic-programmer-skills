# Chapter 3. The Basic Tools

## Theme
Use tools to improve accuracy and speed: plain text, shell power, editor fluency,
version control, and disciplined debugging.

## Signals (when to apply)
- Repetitive manual steps or brittle scripts.
- Debugging relies on guesswork instead of evidence.
- Inconsistent editor or tooling use across the team.
- Tests are missing or added after the fix.

## Tips
- Tip 25: Keep Knowledge in Plain Text
- Tip 26: Use the Power of Command Shells
- Tip 27: Achieve Editor Fluency
- Tip 28: Always Use Version Control
- Tip 29: Fix the Problem, Not the Blame
- Tip 30: Don't Panic
- Tip 31: Failing Test Before Fixing Code
- Tip 32: Read the Damn Error Message
- Tip 33: "select" Isn't Broken
- Tip 34: Don't Assume It--Prove It
- Tip 35: Learn a Text Manipulation Language
- Tip 36: You Can't Write Perfect Software

## Apply in code review
- Ask for a failing test that reproduces the bug before the fix.
- Prefer scripts and commands that are repeatable and versioned.
- Encourage evidence-based debugging and careful reading of errors.

## Apply at task start
- Identify repeated steps and automate early.
- Decide how to capture knowledge in plain text (docs, README, scripts).
- Validate assumptions with small experiments instead of speculation.

## Prompts to ask
- What will we have to do more than twice? Can we automate it?
- What evidence would settle this debate quickly?
- Have we reproduced the issue with a minimal failing test?
