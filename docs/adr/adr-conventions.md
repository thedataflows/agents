---
type: Reference
title: ADR conventions
description: How to write, number, accept, and replace an Architecture Decision Record.
tags: [adr, conventions]
---

# ADR conventions

An Architecture Decision Record (ADR) records one architectural decision and
the reason for it.

## One ADR, one decision

Each ADR contains exactly one decision. Do these two tests before you create
the file:

1. Write the decision as one sentence that starts with "We will". If the
   sentence contains two choices, you have two decisions.
2. Ask: "Can we reverse one part and keep the other part?" If the answer is
   yes, you have two decisions.

If you have two or more decisions, create one ADR for each decision. Link
them in **Related**.

Example:

- One decision, one ADR: "We will keep all configuration in one YAML file."
- Two decisions, two ADRs: "We will keep all configuration in one YAML file
  and reload it without a restart."

Put implementation tasks in an [issue](../issues/issues-conventions.md), not
in the ADR.

## Create an ADR

1. Take **Next number** from [index.md](index.md), then increase it by one in
   that file. Never reuse a number, even after its ADR is deleted.
2. Copy [TEMPLATE.md](TEMPLATE.md) to `NNNN-kebab-case-title.md`, for example
   `0001-use-a-single-binary.md`.
3. Replace `NNNN` and every `<placeholder>`. Keep all sections, in order.
4. Add one line to the ADR list in `index.md`:
   `* [ADR 0001: Use a single binary](0001-use-a-single-binary.md) - <description>`

## Status

- `Proposed`: the user has not approved the decision. It is not in force.
- `Accepted`: the user approved the decision. It is in force. If another
  document disagrees with it, the ADR wins. Correct the other document.

## Replace a decision

Do not change the decision in an accepted ADR. Replace the ADR. Use the same
steps to withdraw a decision: the new ADR records the withdrawal.

1. Create a new ADR. Write the old number in **Supersedes** as plain text. In
   **Context**, say why the old decision no longer applies.
2. Wait until the new ADR is `Accepted`.
3. Search the repository for the old number. Update each reference to the new
   ADR, except the **Supersedes** field.
4. Delete the old ADR and its line in `index.md`. Git keeps the old text.
