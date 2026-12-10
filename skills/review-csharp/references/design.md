# Design and simplicity

## Keep abstractions purposeful

Write the simplest direct code that solves the current problem.
Add an abstraction, wrapper, interface, or base class only when it reduces complexity today.
Delete obsolete code paths.

## Use standard composition

Use composition and standard dependency injection to wire dependencies.
Accept library and framework defaults unless a concrete requirement calls for overriding them.

## Keep changes focused

Scope changes to the task at hand.
Defer speculative flexibility and optimization until concrete evidence justifies them.
