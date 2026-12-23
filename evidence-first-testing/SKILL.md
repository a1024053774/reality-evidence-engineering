---
name: evidence-first-testing
description: Preserve failure evidence and prove that a fix works and that its test detects the defect. Use when the cause of a bug is unknown, when a failure is flaky or hard to reproduce, when a review finding needs a reproduction, or when a fix or test must be proven to work. Do not use for a routine fix whose cause is already clear, or for documentation-only or formatting-only work.
---

# Evidence-First Testing

A green test proves only that the current code satisfies that test. To call a test regression
evidence, show the counterfactual: the focused signal rejects the faulty behavior and accepts
the repaired behavior.

## Choose the claim and evidence

First classify what the red state means:

- **Defect reproduction:** the current implementation violates an existing contract.
- **Contract test:** requested new or changed behavior is not implemented yet; an expected red
  state is not proof of a pre-existing defect.
- **Flaky or environment-specific failure:** logs, inputs, seeds, timing, versions, and
  environment details must travel with the result.

Before implementing or repairing the claimed behavior, obtain the smallest reliable signal:

- an existing failing test;
- a reproduction through the real entry point, such as an end-to-end run, request, or command;
- a build, type-check, or trace that exposes the defect;
- an isolated test, only when the end-to-end path cannot pin the defect down; write down the
  ways the unit could fail before writing that test;
- for flaky or environment-specific failures, preserved logs, inputs, seeds, timing, and environment details.

Record the exact command or procedure, inputs, expected result, observed result, environment,
and exit status. Confirm that the signal fails for the expected reason. An unrelated setup,
fixture, import, or environment failure is not red-state evidence.

## Enforce the gate

For bug fixes, regression tests, and behavior changes with a testable contract, use this order:

1. Inspect and diagnose without changing the relevant behavior.
2. Run the focused signal against the current code and record the red-state result.
3. Make the smallest justified implementation change.
4. Re-run the same signal and confirm it turns green.
5. Run the tests that cover the change, and any broader check the repository, the user, or a
   still-credible failure category requires. Broaden further only when the changed contract,
   boundary, or failure mode requires it. Run the full suite at the integration point, or
   when the change touches a surface many tests depend on; when CI runs it on the pull request,
   that run is the integration point. A full-suite pass shows that existing behavior did not
   regress, not that the change works. Do not use a fixed test count or line-count comparison
   as a substitute for evidence.

Do not begin the implementation step until a focused signal exists. A bug fix requires
defect-specific red-state evidence; a new behavior may use an expected-red contract test.
If no safe red state or counterfactual can be established, report the evidence as INCOMPLETE
instead of calling the test regression-proof. Reading code, adding diagnostic logging, or
creating a test fixture is allowed when it does not repair or bypass the claim.

When a task plan or status mechanism exists, leave implementation pending in that record until
the evidence step is complete.

## Review findings

A finding from a review is a defect claim. Before changing code for it, reproduce it as a
focused red signal under the gate above. If it does not reproduce, answer with that evidence
instead of patching. If it falls under a non-goal or outside the task, record it as separate
work instead of fixing it in this change.

- A finding that names a class covers every instance: reproduce one, then fix all of them in
  this change, not only the line the review pointed at.
- A finding tagged `[pre-existing]` was not introduced by this change: record it as separate
  work; it does not block this change.

## Ordering contracts

Use this when the contract itself is the order in which several asynchronous sources change the
same state, and either the same class of ordering defect appears a second time or a wrong order
would grant unauthorized execution, repeat a side effect, or lose data:

1. Write the invariants first: the properties that every order must keep.
2. Search a small scope systematically: each event 0 to 2 times, with a timeout treated as an
   event that can happen at any point instead of a real duration. When the logic is a pure state
   transition, `(state, event) -> (state, effects)`, enumerate every order within that bound;
   otherwise run seeded random schedules over the real module, replacing I/O only at its boundary.
3. Turn each counterexample order into a regression test that keeps its sequence or seed.

This is an isolated test of the ordering logic; the real entry point still needs its own run.
The number of review rounds is not coverage.

## Validate the test itself

Tests come in two kinds. Development tests are yours to add, change, or delete under the rules
below. Acceptance tests are written from the requirement before implementation, confirmed by
the user, and frozen while you implement: the paths under `## Acceptance surfaces` in the
repository's `REVIEW.md`, or, without it, under an evaluation directory such as `eval`,
`benchmark`, or `golden`. Do not edit one to make it pass. If you believe one is wrong, stop
and report it; changing it changes the requirement.

When adding or changing tests:

- Make assertions observable and specific to the claimed behavior.
- Keep the expected result independent from production code, constants, helpers, or generated
  answers; derive it from the requirement or another independent source. A test written from
  the implementation's own output only restates it.
- Verify that a new regression test fails on the faulty implementation.
- Check that a repaired flaky test is stable across enough repetitions to support the claim.
- Add coverage for distinct acceptance conditions or credible failure modes, not to reach a
  preset number of cases.
- A test may be more involved than the implementation when it exercises a real boundary or
  independent oracle; explain that evidence need instead of judging by code length.
- Avoid weakening, deleting, skipping, or broadly mocking a failing assertion merely to make the suite green.
- Distinguish product defects, test defects, and environment defects before editing.

## Recover when the fix came first

If behavior was already changed, restore the missing counterfactual by running the test against one of:

- the parent or known-bad revision;
- the implementation with the relevant fix temporarily reverted;
- a targeted mutation that recreates the defect.

Preserve unrelated working-tree changes while doing this. If no safe counterfactual is feasible,
state that the post-change pass is real but the regression proof is unverified; a first-run pass
is not sufficient.

## Report evidence

Report:

- **Focused signal:** command or procedure and the input;
- **Before change:** red result and why it is the expected failure;
- **Change:** the smallest behavior change made;
- **After change:** green result from the same signal; this is the evidence that the change works;
- **No regression:** the broader suite or check and its result, or that CI runs it; a full-suite
  pass belongs here, never as evidence that the change works;
- **Limitations:** missing reproduction, unsafe counterfactual, or environment constraint.

State limitations plainly when the original failure could not be reproduced.
