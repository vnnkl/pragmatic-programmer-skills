# Chapter 5. Bend, or Break

## Theme
Architect for change: reduce coupling, contain global state, and structure code around
clear boundaries and data flow.

## Signals (when to apply)
- New features require touching many modules.
- Shared global state is spreading or hard to reason about.
- Inheritance hierarchies are rigid or overused.
- Configuration is hard-coded or scattered.

## Tips
- Tip 44: Decoupled Code Is Easier to Change
- Tip 45: Tell, Don't Ask
- Tip 46: Don't Chain Method Calls
- Tip 47: Avoid Global Data
- Tip 48: If It's Important Enough to Be Global, Wrap It in an API
- Tip 49: Programming Is About Code, But Programs Are About Data
- Tip 50: Don't Hoard State; Pass It Around
- Tip 51: Don't Pay Inheritance Tax
- Tip 52: Prefer Interfaces to Express Polymorphism
- Tip 53: Delegate to Services: Has-A Trumps Is-A
- Tip 54: Use Mixins to Share Functionality
- Tip 55: Parameterize Your App Using External Configuration

## Apply in code review
- Reduce hidden dependencies and shared mutable state.
- Push logic toward data-centric design and clear interfaces.
- Prefer composition over deep inheritance chains.

## Apply at task start
- Identify boundaries that allow independent change.
- Decide what should be configuration or metadata vs code.
- Plan how state will flow through the system.

## Prompts to ask
- If we change X, how many modules will be affected?
- Where is state stored, and who is allowed to mutate it?
- Would composition or a service boundary reduce coupling here?
