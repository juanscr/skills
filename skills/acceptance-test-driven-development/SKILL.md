---
name: acceptance-test-driven-development
description: Use when defining acceptance specs or driving implementation from approved acceptance tests.
---

# Acceptance Test-Driven Development

Agree on what proves success before implementing it. Use two distinct child
workers in sequence: `spec-executor` writes the failing tests; an implementer
makes them pass. The coordinator owns approval and the handoff, not either
worker's implementation.

## Define the contract

Read the request and relevant repository behavior. Ask the user for decisions,
not facts you can look up. Split the work into coherent behavior slices.

State acceptance criteria as observable outcomes. For each settled phase,
write a Spec table:

| Field | Contents |
| --- | --- |
| ID | `SPEC-<phase>.<n>` |
| Criterion | Exactly one `AC-<phase>.<n>` it proves. |
| Kind | `behavior` (observable outcome) or `structural` (the structure is the requirement: schema, public types, module boundaries). |
| Seam | Where it is verified: E2E, API, UI, schema, or public type. Prefer E2E. |
| Example | Concrete given / when / then with literal values, or the exact required structure. |

For standalone work, use one slice numbered `1`. Every criterion has at least
one spec item; every item traces to exactly one criterion. Cover meaningful
failure and boundary cases, not implementation details. Use `structural` only
when the user requires the structure itself.

Resolve ambiguous expectations with the user. Get explicit approval of the
criteria and examples before writing tests. When called by `design-plan`,
include them in the plan's approval and return control; do not start execution.
When `amend-plan` adds or corrects items during an approved run, its rules decide
who approves them.

## Write the failing spec

Use `model-selection` before dispatch. Delegate to a child worker running
`spec-executor`, following `test-quality`. Give it the approved spec, acceptance
criteria, repository, branch, and validation commands. It writes tests, not
feature behavior.

Require its spec commit, spec-to-test mapping, and evidence that each test
fails because the required behavior or structure is missing. Broken setup is
not a valid failure. Report already-satisfied items instead of forcing them to
fail.

Check the tests once with `code-review` in `Spec` mode. `spec-executor` fixes
the blockers in one new commit. Do not check again: carry anything still open
into the final review and start implementation.

## Implement independently

Then dispatch a different child worker. Pass only the approved spec and its
criteria, the acceptance tests and mapping, open findings from the check, and
the repository, branch, and validation commands. Do not pass an implementation
plan or solution sketches. The implementer owns the approach; the spec owns
the requirements.

The implementer follows `test-quality`, makes the tests pass, and refactors
while keeping them green. It may add focused tests.

## Correct a wrong test

The implementer fixes a spec test that misstates its approved example or has a
broken setup. It does not pause, ask, or hand the test back. The fix:

- goes in its own commit, with test changes only;
- still asserts the approved example and still fails without the behavior; and
- is reported with the spec ID, the evidence, and the reason.

A test is not wrong because the implementation fails it. Never weaken one to
make it pass. The final review checks each correction against the approved
example.

## Resolve without the user

Do not ask the user to settle test defects, harness problems, review findings,
or implementation choices. When an approved criterion or example is itself
wrong, the coordinator makes the smallest correction that keeps the outcome,
records why, and reports it at the end; use `amend-plan` for an existing plan.
Ask only when an approved outcome, public contract, or decision must change,
and continue unaffected work meanwhile.

Require passing acceptance tests, relevant regression tests, and repository
checks. Report unproved criteria and blockers plainly.

For planned phases, `execute-phase` owns dispatch, spec checks, review, and
execution state. Follow its workflow with this worker boundary; do not start
a second execution flow.
