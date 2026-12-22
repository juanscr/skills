# Skills

Personal Copilot CLI skills for understanding, designing, implementing, and
reviewing software with AI while keeping engineering decisions human-owned.

## Install

Run from PowerShell:

```powershell
.\scripts\install.ps1
```

The script registers this repository's `skills` directory with Copilot CLI and
verifies every repository skill is available. Existing personal skills are left
unchanged.

In an active Copilot CLI session, run `/skills reload` after installation.

## Main entrypoints

| Skill | Use it when |
| --- | --- |
| `/design-plan` | Start a complex feature: research the repository, settle decisions with you, and approve a plan you understand. |
| `/continue-plan` | Check on a planned feature, or resume running it from its execution-progress file. |
| `/code-review` | Review a local change against a fixed Git revision and its originating issue or spec. |
| `/pr-review` | Review a GitHub or Azure DevOps PR, inspect findings, and approve which comments may be posted. |
| `/address-pr-comments` | Classify active GitHub or Azure DevOps PR feedback, settle conflicting or No-Go decisions, then implement, push, and resolve; reply only when an explanation or question is needed. |
| `/babysit-pr` | Hand off one of your PRs: publish a draft, keep the build green, address reviewer comments, and merge once approved. A background polling script wakes the agent only when something changes. |
| `/improve-codebase-architecture` | Identify deepening opportunities and save each as a reusable architecture-improvement spec. |
| `/handoff` | Hand the session to a fresh agent. With an active plan, it checkpoints and pushes the work and returns the `/continue-plan` command. |

## Expected flow

You are heavily involved in planning; after you approve the plan, the agent
runs it through merge.

1. Invoke `/design-plan` in the target repository. Ask about anything you
   don't understand, then approve the plan: problem, design, decisions, phase
   outcomes, the spec, where each spec item maps to one acceptance criterion,
   and how it will be executed. **Approval authorizes the agent to publish and
   merge every phase.** To limit that (for example, "stop at draft PRs"), say so
   when approving.
2. The same agent coordinates the feature through `continue-plan` and
   `execute-phase`. Per phase, `spec-executor` turns the spec into failing
   tests, which are checked once. An implementer makes them pass and fixes any
   test that is wrong. `code-review` runs one full review and one follow-up.
   `execution-progress.json` records state.
3. The agent opens the PR, and `babysit-pr` takes it to merge. Meanwhile, the
   agent starts the next phase.

It asks you only when an approved outcome, public contract, or decision must
change, a real blocker can't be fixed within the plan, a step needs your access
or proof of presence, or the next phase needs a deployment. It fixes acceptance
criteria, examples, and tests on its own through `amend-plan`, and reports those
changes.

Use `/continue-plan` with only the folder for status. Ask it to execute the plan
to resume a run. Plans approved before this flow existed ask once whether to run
through merge. Plans are HTML by default. Legacy HTML logs are migrated before
work begins.

## Miscellaneous

- `/grilling` stress-tests a plan, decision, or idea through decision-frontier
  questions.
- `amend-plan` is invoked by planning and execution skills when evidence
  changes the plan.
- `/wait-what` asks the agent to re-explain its last response with more context
  and simpler language.
- `/improve-codebase-architecture` creates one candidate spec per finding under
  `~/Documents/coding-specs/<repository>/architecture-improvements/`. Select a
  candidate and use it as input to `/design-plan`.
- `pr-description` prepares every PR description from the repository template,
  intent, architecture, validation, and future direction.
- `human-voice` writes concise responses in simple English and avoids redundant
  replies for fully addressed pull-request feedback, including equivalent
  implementations.
- `test-quality` supplies the shared rules for behavior-focused tests and
  boundary-aware mocking used by implementation and code review.
- `acceptance-test-driven-development` defines approved criteria and examples,
  then separates spec development and implementation into distinct child workers.
- `spec-executor` writes a phase's approved spec as failing tests before
  implementation.
- `model-selection` owns model, reasoning, and context choices for delegated
  implementation, research, review, and visual work.

## Credits

`grilling`, `wait-what`, and `improve-codebase-architecture` are copied from,
and `handoff` and `test-quality` are adapted from,
[mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills).
They are used under the MIT License. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
