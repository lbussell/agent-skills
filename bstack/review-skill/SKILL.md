---
name: review-skill
description: >-
  Review and tighten agent skills and instruction files for clarity, brevity, and structure.
  Use when reviewing or editing a SKILL.md file, skill reference files, or AGENTS.md instructions.
---

# Review a skill

Check whether each addition belongs in the file before editing its wording.
Apply [technical-writing](../technical-writing/SKILL.md) and [unslop](../unslop/SKILL.md) only to content that should stay.

## Guard the context budget

- Require every addition to prevent a real mistake an agent would make when reading the code alone.
- Apply the highest bar to root instruction files (`AGENTS.md`, `.github/copilot-instructions.md`); keep only guidance that most sessions need.
- Recommend deleting or reverting details that are already self-explanatory in source files, comments, or build configs, even when they are accurate project facts.
- Recommend deleting implementation narration and code or file-tree summaries; suggest moving content to an on-demand skill only when it is a reusable multi-step workflow.
- Flag overbearing global rules that restrict legitimate workflows or belong in personal instructions.

## Cut what the model and tools already handle

- Delete explanations of general reasoning, debugging mechanics, tool-use basics, and default agent or platform behavior.
- Delete disclaimers that list files, schemas, or scripts that do not exist in the repository.

## Remove contrast framing

- Rewrite "X, not Y", "X rather than Y", and "Do not X; instead Y" sentences into direct positive instructions.
- Replace negative aphorisms ("X is a symptom, not a root cause") with the action to take ("Read the child log to find the root error").
- Keep "Do not..." rules only for hard guardrails where the agent might take a harmful action.

## Deduplicate across files

- Keep `SKILL.md` focused on the workflow steps.
- Put lookup tables, rubrics, and tool pitfalls in `references/` and link to them once.
- Do not summarize `references/` files inline in `SKILL.md` or repeat rules across sections.

## Use simplified technical english

- Put one instruction or one main idea in each sentence.
- Start instructions with a plain imperative verb (`Check`, `Use`, `Ask`, `Compare`, `Fetch`, `Report`).
- Put conditions (`If ...`, `When ...`) before the action they control.
- Replace abstract terms, `-ing` tails (`...verifying that`), and slash-packed compounds (`organization/project`, `head/merge`) with plain words and `and` or `or`.

## Check links and review output

- Confirm that every linked file, heading anchor, command, and referenced skill exists.
- Base pull request comments only on the current diff, never on deleted files from earlier commits on the branch.
- Keep each comment focused on one issue, and do not add wording suggestions on lines you recommend removing or moving.
- Use `suggestion` blocks only for small, localized edits or deletions; question unnecessary or overly detailed sections concisely instead of rewriting them.
