---
name: amend-plan
description: Use when amending a plan spec.
---

# Amend Plan

Change the smallest part of an approved plan that the evidence affects, keep
its history, and return an exact next action. The coordinator runs this skill;
workers return evidence to it.

Read the Agent's log, then only the affected plan sections and repository
paths.

## Who decides

Does the change alter a phase outcome, a public contract, or a recorded
decision?

- **No: the agent decides.** This covers acceptance criteria and spec examples
  that are wrong, ambiguous, untestable, or missing, as well as validation
  commands, stale facts, implementation choices, and splitting or reordering
  phases. Pick the smallest change that keeps the outcome, record it with its
  evidence, and continue without asking. Mention it in the PR description, in
  product language, and in the final report.
- **Yes: the user decides.** Record the amendment as pending and present the
  evidence, the affected decision, options, and a recommendation. Block only
  the work that depends on the answer and continue the rest. Use `grilling`
  when more than one decision is open.

An implementation that fails a criterion or example is not evidence that it is
wrong. Never relax one to make the work pass. Fixing a test that misstates its
approved example is not an amendment.

If the feature's objective or overall design no longer holds, record the
evidence and tell the user to invoke `design-plan` with this feature folder.

Size and effort do not decide who owns the change; what it changes does.

## Apply

1. Append an amendment entry to the Agent's log.
2. Update only the owning plan section. Mark replaced text **Superseded**, add
   the replacement, and link the amendment ID.
3. For a split, follow the split rules in
   `../design-plan/references/artifact-requirements.md`, update the plan's
   phase list, and move the parent's execution state to the child that
   continues it. The review fixed point does not change. A phase that already
   has a pull request keeps it; split off only the remaining work.
4. Update phase status, blockers, and `current` in the log.

## Resume

After an agent decision, return control to the caller at once. After the user
approves, clear the blocker and do the same. After rejection, keep the affected
work blocked, record the reason, and set the next action to a revised proposal
or `design-plan`.
