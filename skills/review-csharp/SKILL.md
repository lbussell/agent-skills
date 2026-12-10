---
name: review-csharp
description: >-
  Review C# code changes for design, correctness, test value, and idioms.
  Use when reviewing C# pull requests or local C# diffs.
---

# Review C# code

Review the change against the best-practice references below.
Evaluate design, scope, and correctness before idioms.
Skip mechanical formatting and style issues that `dotnet format`, `.editorconfig`, or analyzers catch.

## Load relevant references

Load only the references that apply to the diff:

| Area | Reference |
| --- | --- |
| Architecture, abstractions, and scope | [Design and simplicity](./references/design.md) |
| Models, control flow, and errors | [Types and control flow](./references/types-and-control-flow.md) |
| Nullability and analyzers | [C# idioms](./references/idioms.md) |
| Unit and integration tests | [Testing](./references/testing.md) |

## Format review output

- Base pull request comments on the current diff only, and keep each comment focused on one issue.
- Skip minor idiom comments on code you recommend deleting or redesigning.
- Use `suggestion` blocks only for small, localized edits.
- Question unnecessary abstractions or large sections concisely, and omit full rewrites.
- For local diff reviews, group findings by impact (correctness and design first, then tests and idioms) with file and line references.
