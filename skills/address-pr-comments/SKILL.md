---
name: address-pr-comments
description: Use when addressing pull request feedback.
---

# Address Pull-Request Comments

Turn the active feedback on one pull request into an evidence-backed action
plan, settle what you can, ask only about what needs the user's judgment, then
implement it and close the loop with every commenter.

## Input

| Input | Required | Description |
| --- | --- | --- |
| Pull request URL | Yes | A GitHub or Azure DevOps pull-request URL. |

## 1. Gather feedback and intent

Read the PR, its code, and every active comment thread. Identify the PR's
intent from the first of these that exists:

1. current approved specification linked from the pull request, plan or
   repository;
2. linked issue or work item;
3. pull-request description and acceptance criteria; and
4. the observable purpose of the complete diff.

When no approved specification exists, make a best attempt from the linked
artifact, pull-request description, and diff. State the missing specification
as a confidence limit; do not block analysis solely because it is absent.

## 2. Classify every active comment

Verify each comment by classifying:

- **Material fixes:** correct, in-scope feedback with a concrete benefit to the
  pull request, including readability, security, or test quality.
- **Conflicting:** a valid concern that conflicts with the spec.
- **No-Go:** incorrect or already satisfied feedback, a repeated decision with
  no new evidence, or a suggestion without a concrete benefit.

Assess the substance rather than the commenter's wording or authority.
Deduplicate comments with the same root cause, but preserve every provider
identifier so every active comment receives its own disposition and thread
closure. A disposition does not require a reply.

## 3. Present the plan

Decide yourself what you can settle. Implement a Conflicting comment when you
judge the change sound and it needs no user decision, and record why. Present
only the comments that need the user's judgment, Conflicting ones first. When
none do, go straight to fixing. A user-approved No-Go or Conflicting override
becomes an explicit scope decision; record that decision with the change.

When the pull request belongs to a plan, `amend-plan` decides who settles a
comment that conflicts with the plan.

## 4. Implement with the right test boundary

For each approved change, choose a proportionate method:

- When feedback changes substantial feature behavior, write acceptance tests
  for the new behavior first, confirm they fail, then implement.
- Implement narrow bug fixes, CI or build changes, test-only changes,
  behavior-preserving refactors, naming changes, comments, and documentation
  directly.
- Follow `test-quality` whenever tests are added, changed, or reviewed. For a
  bug, prefer a focused behavior-level regression test when it provides useful
  evidence. If one is not feasible, record why and use the narrowest reliable
  validation instead.

Run the repository's smallest existing targeted validation throughout, then its
required final validation.

## 5. Push and close every comment

For fully addressed feedback, post no reply and resolve the thread after the
pushed fix is verified. This is the default whether the suggestion was applied
literally or addressed with an equivalent implementation. Do not restate the
suggestion, summarize the fix, or post an acknowledgment just to close a thread.

Invoke `human-voice` only when a disagreement, unanswered question, or meaningful
implementation difference needs explaining. If it returns
`RESOLVE_WITHOUT_REPLY`, post no reply. Keep threads open while a question or
required fix remains unresolved. For feedback not accepted, explain the
decision and, if supported, mark the thread Won't Fix.
