# C# idioms

## Nullability

Satisfy nullable reference type checks directly.
Avoid the null-forgiving operator (`!`).

## Formatting and analyzers

Delegate mechanical formatting and style to `dotnet format`, `.editorconfig`, and analyzers.
Require a clear reason for each analyzer suppression, and verify it does not hide a bug or design flaw.
