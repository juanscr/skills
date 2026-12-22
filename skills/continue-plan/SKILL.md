---
name: continue-plan
description: Use when continue plan is invoked.
---

# Continue Plan

Act as the feature coordinator: restore the current position and route the
requested action. The coordinator is the only writer of the plan and the
Agent's log.

## Input

An absolute feature folder, or a feature name to find under
`~/Documents/coding-specs`. A match must contain `execution-progress.json` or a
legacy `execution-progress.html`. Ask when several match; when none match, the
feature needs `design-plan`.

## Load

1. Read `execution-progress.json` following
   `../design-plan/references/artifact-requirements.md`. For a legacy log, apply
   `../design-plan/references/legacy-normalization.md` first.
2. Read the plan for the goal, design, decisions, and phases.
3. Pick the current phase: the one `in progress`; otherwise one in `review` or
   `blocked`; otherwise the next `not started` phase whose dependencies are
   met. Read its phase notes when present. A phase in `review` may be babysat
   while the next one is in progress.

The live repository remains source truth for code.

## Take over after a handoff

When the coordinator is `handoff-ready` or another coordinator may still be
active, confirm nothing else is writing before claiming ownership. Restore the
work from the recorded checkpoint branches and update paths in the log. A
missing checkpoint is a blocker, not permission to restart from the target
branch. The recorded `authorization` carries over; a handoff neither adds to it
nor resets it.

Then set `coordinator` to yourself, `active`, keeping handoff history.

## Route

With no action given, report the feature, current phase and status, blocker or
next action, PR, and one recommended next step. Wait.

**Execute the plan** means run every remaining phase through merge with
`execute-phase`, without returning to the user between phases. **Resume the
recorded action** means follow `current.action`, then keep executing the plan.
Both need the log's `authorization`. When it is absent, as in logs from before
it existed, ask once whether to run through merge and record the answer.

- Phase work (implement, review, publish, PR feedback): invoke `execute-phase`.
- Plan changes or a decision on a pending amendment: invoke `amend-plan`, then
  `execute-phase` for whatever it leaves unblocked.
- A satisfied blocker condition: verify it, clear the blocker, and continue.
- A merged PR, reported by `babysit-pr` or the user: verify the merge with the
  provider, mark the phase `complete`, and continue with the next phase.
- A context question: answer from the artifacts and repository.
- Handoff or clearing the session: invoke `handoff`.

While a phase is blocked, continue with a later phase that does not depend on
it and record it as current. When every phase is complete, set the coordinator
`complete` and report the merged PRs, the amendments you decided, and the
follow-ups.
