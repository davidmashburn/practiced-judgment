# Execution and recovery

Use these instructions to create a separate resume log for the next agent. The user-facing answer is the merge
decision in [SKILL.md](../SKILL.md): order, status, and recommendation. Link
this log from that answer. Do not paste it, and do not make the user read it to
learn what to merge.

Keep the log in the existing local workflow location or a disclosed run directory
outside the source worktree. Reuse an adequate log; do not commit it by default.
Keep source refs, integration refs, recovery refs, and the intended destination
distinct.

Record candidates that affect the plan, plus the ordered steps. Omit
remote-tracking duplicates of an unchanged local ref, the destination ref itself,
and clean ancestors already in the destination except as a count. A dirty
worktree is a candidate even when its branch tip is already in the destination.
Do not repeat an equivalence paragraph on every absorbed ref.

## Record before acting

Capture:

- Run identity, repository/common Git directory, observation time, and requested
  endpoint, including applicable authorization and repository merge policy.
- Dispositions for candidates that affect the plan, including dirty worktrees
  whose tips are already in the destination, plus groups and dependency edges.
- Full source refs and commit IDs, destination ref and commit, integration
  worktree/ref, and the expected starting accumulator for each group.
- Ordered steps with operation, source commit(s), expected accumulator, intended
  behavior, checks, and resulting commit when known.
- Recovery refs, check evidence tied to commits, conflict decisions, blockers,
  freshness limits, and next action.

Step states are **planned**, **running**, **verified**, **blocked**, or **skipped**
with a reason. “Running” includes an integration committed but not yet checked.
“Verified” requires both the intended content and required checks; a skipped step
does not count as integrated. If required checks are unavailable, record a blocked
or incomplete result rather than treating a waiver as a test pass.

For a dependency group that is only testable as a unit, record that unit and its
validation boundary up front. Intermediate commits remain unverified until the
unit's checks establish the result. This allows coupled changes without masking
unexpected failures behind later merges.

## Perform a step

1. Check the current record against actual refs, HEAD, worktree state, and pending
   Git operations. A dirty integration workspace may contain user or interrupted
   work; inspect it rather than automatically stashing or resetting it.
2. Preserve each pinned input and starting target with run-owned recovery refs,
   without overwriting existing refs. Record a verified checkpoint after each
   validated step/unit. Use immutable commit IDs for operations and safe argument
   handling for branch names; do not interpolate untrusted names into shell code.
3. Mark the step running with its expected accumulator and source before invoking
   Git. Record the resulting commit immediately after integration, before tests.
   A fast-forward or already-up-to-date operation may create no new merge commit;
   explicitly record its outcome and still assess the intended behavior.
4. Inspect the result and run the checks. Mark verified only with matching content
   and check evidence. On conflict, failed checks, or uncertain intent, mark blocked
   with the current Git state and the next useful action. Preserve useful diagnostics
   outside the source tree and avoid retrying an unchanged failure.

## Reconcile an interrupted run

The log is evidence, not authority over the repository. Resolve every recorded ref
and compare actual HEAD, parents, index/worktree changes, and in-progress operation
to the expected step. A process may have committed successfully before the record
was updated. Verify the exact source/parent relationship and intended content; for
squash/replay, inspect the resulting diff and provenance since ancestry is
insufficient. If that result already exists, record it and run the missing checks
instead of integrating it again. Ambiguous or foreign commits require reconciliation,
not automatic adoption or reset.

If a Git operation is still active, establish that it belongs to this run before
continuing or aborting it. Inspect existing conflict resolutions and uncommitted
work before either action. If inputs, the destination, or the accumulator moved,
recompute the affected remainder and validation scope. Preserve verified evidence
for unchanged commits, but do not transfer it to changed content. A missing source
ref is not proof of completion; the recorded commit and recovery ref preserve the
input for a deliberate decision.

## Recovery and completion

For a failed active operation owned by this run, use its normal Git abort mechanism
when safe. To abandon a committed local attempt, prefer a fresh run-owned integration
branch/worktree at the last verified checkpoint, retaining the failed attempt for
inspection. Do not reset an occupied branch or discard later user changes. Published
history requires its own authorized recovery operation rather than local reset.

Account for every selected input and intended behavior at the final group result,
including omissions, superseded work, and conflict resolutions. Run cumulative
checks at that revision. Local completion does not establish hosted CI or current
destination compatibility; verify those when the requested endpoint requires them.
Leave the record, resulting refs, recovery points, and outstanding decisions usable
by the next agent without replaying completed steps.
