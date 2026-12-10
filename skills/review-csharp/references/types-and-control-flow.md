# Types and control flow

## Model data clearly

Use strongly typed models and signatures for domain concepts.
Avoid tuples, `object`, stringly typed values, duplicate fields, and redundant parameters.
Choose names that make each symbol's type, intent, and return value obvious.

## Keep control flow direct

Keep control flow flat and easy to trace.
Break up deeply nested branches and dense expressions.
Represent optional or branching states explicitly.
Avoid using `null` as implicit control flow.

## Verify execution and errors

Trace end-to-end execution for bugs, unhandled edge cases, duplicate work, and unnecessary I/O or network calls.
Catch exceptions deliberately and write actionable error messages at the point of failure.
