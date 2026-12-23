---
type: Reference
title: Issue conventions
description: How to write, number, update, and close an issue.
tags: [issue, conventions]
---

# Issue conventions

An issue describes one unit of work that is not complete: a feature, bug,
task, or chore. It says what must happen. An
[ADR](../adr/adr-conventions.md) says why a decision was made.

An issue cannot change an accepted ADR. If the work needs a different
decision, replace the ADR first.

## Create an issue

1. Take **Next number** from [index.md](index.md), then increase it by one in
   that file. Never reuse a number, even after its issue is deleted.
2. Copy [TEMPLATE.md](TEMPLATE.md) to `NNNN-kebab-case-title.md`, for example
   `0001-config-file-not-reloaded.md`.
3. Replace `NNNN` and every `<placeholder>`. Keep all sections, in order.
4. Add one line to the issue list in `index.md`:
   `* [ISSUE 0001: Config file not reloaded](0001-config-file-not-reloaded.md) - <description>`

If the issue has an implementation plan, save the plan in `docs/plans/` and
link it in **Related**.

## Status

- `open`: work has not started.
- `in-progress`: work has started.
- `blocked`: work cannot continue. Write the reason in **Problem**.

There is no status for completed or rejected issues. Delete them.

## Close a completed issue

Close the issue only when all three conditions are true:

1. Every acceptance criterion is met and checked. If the user agreed to
   different work, correct the criteria first.
2. You ran the end-to-end check on the real system, and the result matches
   **Expected**. Unit tests alone are not sufficient.
3. The change is merged.

Then do these steps in one commit:

1. Delete the issue file and its line in `index.md`.
2. Change links to the issue into plain text.
3. In the commit message, write the issue number, the SHA of the merged
   change, the check that you ran, and the result that you observed.

## Close a rejected issue

Only the user can reject an issue. Do steps 1 and 2 above. In the commit
message, write the issue number and the reason for the rejection.
