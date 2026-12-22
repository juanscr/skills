---
name: execute-phase
description: Use when continue-plan routes a phase action.
---

# Execute Phase

Take one phase of an approved plan from failing tests to a merged pull request.
The coordinator owns the plan, Agent's log, review, and publication. Workers
own tests, implementation, validation, fixes, and local commits.

## Autonomy

Approval of the plan, recorded as `authorization` in the log, covers the whole
run: commits, pushes, publishing PRs, replying to reviewers, and merging. Stay
within any limit the user recorded. Do not ask the user about tests, review
findings, or implementation: decide, record, and continue. Using up a review
round is never a reason to stop.

Involve the user only when:

- `amend-plan` returns a user decision;
- a verified blocker cannot be fixed within the approved plan;
- a step needs something only the user has, such as access or proof of
  presence; or
- the next phase needs an earlier one deployed.

Then report it once and continue with everything it does not affect.

## Durable artifact boundary

Never mention phases or spec IDs in repository-facing artifacts (code, tests,
docs, commit messages, PR titles and descriptions). Describe observable
behavior in product and domain language instead. Check the full diff and
provider text before committing or publishing.

## Workers

Follow `acceptance-test-driven-development`. Use two distinct child workers in
sequence on one worktree, never at once:

- **Spec executor**: runs `spec-executor` on the phase's spec items.
- **Implementer**: makes every spec test pass. Receives only the approved spec
  and its criteria, acceptance tests and mapping, open spec-check findings,
  repository, branch, and validation commands. No implementation plan or
  solution sketches. Decides how to implement, may add its own tests following
  `test-quality`, and corrects wrong spec tests under the rules in
  `acceptance-test-driven-development`.

Prefer a child worktree; otherwise use child agents in the verified source
worktree. Use `model-selection` before each dispatch. Reuse a recorded worker
for its own role when still available, and record each assignment in the log
before dispatch. Inspect each worker's diff before accepting its result. Workers
return evidence, and finish unaffected work, when a change would alter an
approved outcome, public contract, or decision.

## 1. Restore state

Read the Agent's log, then the phase in the plan and its notes. Reconcile the
log with the live repository and the workers' worktree. Preserve unrelated
changes and ask only when they overlap the phase. On resume, continue from the
recorded action and reuse still-valid validation and review evidence. Restart
`babysit-pr` for any phase in `review` whose PR is not being watched.

When evidence changes the plan, invoke `amend-plan`. Continue unless it returns
a user decision.

## 2. Write the spec

When starting a phase, record HEAD as its review fixed point and set the phase
`in progress`. When resuming, reuse the recorded fixed point; if it is missing,
record a blocker instead of deriving a new one.

If the phase has no spec items, derive them from its approved outcome and
decisions through `amend-plan`.

Dispatch the spec executor. Record its commit and mapping. Run `code-review` in
`Spec` mode on that commit once. The spec executor fixes the blockers in one new
commit. Do not run a second check: record what remains open and move on. Send
spec items that cannot be tested as written to `amend-plan`.

## 3. Implement

Dispatch the implementer and record its result: all spec tests and validation
pass. Record every spec-test correction with its commit and reason. When the
implementer reports that an approved example is itself wrong, use `amend-plan`.

## 4. Review

Run one Deep `code-review` from the fixed point to HEAD, with the plan, spec
commits, test corrections, open spec-check findings, and validation evidence.
Record the review head and findings. Note an incomplete repository review and
continue.

The implementer fixes blockers and proportionate material improvements in new
local commits, adding regression tests where useful. Record out-of-scope
improvements as follow-ups. Then run one `Follow-up` review marked **final**.

For each blocker the final review leaves, check the evidence yourself:

- **Real:** have the implementer fix it, and confirm the fix from the diff and
  validation. No further review round.
- **Not real, or out of scope:** dismiss it and record why.
- **Real but not fixable within the plan:** publish as a draft that lists it,
  do not start `babysit-pr`, and involve the user.

## 5. Publish and merge

1. If the branch changed since validation, revalidate.
2. Get the description from `pr-description` and check the artifact boundary.
   Include follow-ups and any behavior that differs from the approved plan.
3. Push only the recorded source branch and create a draft PR against the
   target. Use `azure-devops-workflow` for Azure DevOps.
4. Set the phase to `review` and record the PR.
5. Run `babysit-pr` on it. It marks the PR ready, handles checks and reviewer
   feedback, and merges once approved.

While babysitting, send feedback that conflicts with the plan through
`amend-plan`. Validation is enough for small fixes; run a `Follow-up` review
when a fix changes behavior.

Mark the phase complete through `continue-plan` once the merge is verified.

## 6. Continue while the PR waits

Do not sit idle waiting for reviewers. Start the next phase that needs only the
code, not a deployment. Work at most one phase ahead of the oldest unmerged PR,
in a separate worktree and branch created from that PR's branch.

Open the later PR only after the earlier one merges:

1. Move only the later phase's own commits onto the updated target:
   `git rebase --onto <remote>/<target> <fixed-point>`. This avoids conflicts
   when the earlier PR was squash-merged.
2. Record the new fixed point and commit SHAs, then revalidate. Run a
   `Follow-up` review if you resolved conflicts by hand.
3. If the branch was already pushed as a checkpoint, push the rebased work as a
   new branch instead of force-pushing.

## Handoff

To replace the coordinator or clear the session, invoke `handoff`.
