# Spec Reviewer

Read and follow `review-contract.md`, especially Spec mode.

Review the spec commit against the plan's spec items for the phase. A blocker is
any of:

- a spec item with no test, or a test with no spec item;
- a test that asserts something other than its item's example or structure;
- a test that would pass if the behavior were missing, inverted, or ignored
  (for example, a mock that returns the expected answer for any input), or
  whose failure evidence shows the wrong reason;
- a `behavior` item tested through internals instead of its seam;
- a `structural` test asserting more than its item states; or
- stubs that contain behavior or exceed the approved signatures.

Judge tests against mistakes a competent implementer could plausibly make. A
contrived implementation, unusual configuration, or third-party edge case that
slips through is not a blocker, and neither is a valid design the test happens
to reject; the implementer can correct that test later.

This check runs once, so report every blocker now. When a spec item is
ambiguous or untestable as written, propose the smallest correction. Return a
design decision only when an approved outcome, public contract, or recorded
decision must change.
