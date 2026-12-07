---
name: branch-reduce
description: Inventory Git branches and dirty worktrees, decide which work to combine and in what order, and execute or resume that reduction. Use when asked which branches to merge, what is uncommitted or unpushed across worktrees, or how to consolidate overlapping branch work. Lead with the merge order and the work that exists only as uncommitted or unpushed changes. A single fork's upstream update belongs to fork-relay.
---

# Branch Reduce

Decide which work should combine, in what order, and what is still only in a
worktree. Then fold each chosen group into a verified integration result.
Fewer branch names, or a clean textual merge, do not establish success.

The user-facing answer is that decision. A ref ledger is a working note. Do not
present it as the result, and do not make the user open it to learn what to merge.

## Answer first

For an inventory or a plan, reply with the merge order and the work that is not
in it. Use a table when more than a handful of branches need a decision.

Merge into `<destination>`, in order:

1. `<branch or worktree>` — what this step adds
2. `<branch or worktree>` — what this step adds that step 1 does not

Then a table of every branch that still needs a decision. One row per short
branch name. When the local ref and its remote-tracking ref match, do not emit
both.

| branch | status | recommendation |
| --- | --- | --- |
| `<name>` | uncommitted in `<worktree>` (N paths); tip already in destination | keep — unfinished; tip is not the work |
| `<name>` | committed locally, not pushed | merge 1st — `<what it adds>` |
| `<name>` | on remote; same tree as `<commit>` already in destination | obsolete — replaced by `<commit>` |

Status says where the unique work actually is. Use the smallest true set:
uncommitted in a named worktree, committed locally and not pushed, on the remote
but not in the destination, already in the destination, diverged from its remote,
or blocked, with the blocker named.

Recommendation is an action plus the reason. Useful actions are `merge 1st`,
`merge 2nd`, and so on into the named destination; `keep` for unfinished,
research, planning, or the only saved copy; `already in <destination>`; and
`obsolete`, naming the replacement. `skip` is not a recommendation. A bare
disposition such as retain, defer, or already reachable is not a recommendation
either.

Add an origin column (thread, task, or pull request) when the user asks where a
branch came from or the origin is already known. Do not hold the merge decision
while searching for an origin. Unknown is acceptable. Do not invent one.

Collapse clean branches already contained in the destination, backup refs, and
archives into a count unless one holds unique uncommitted work or the user asked
about it. Spend explanation on work that might still merge, that is only dirty
in a worktree, or that was superseded by a different commit.

An inventory or planning request does not authorize integration. Execution,
publication, source rewriting, hosted merges, and deletion are separate. Show
this decision before executing. Reuse authorization the user already gave for
the named destination and consequences; do not add an approval ceremony.

## What counts as work

A branch tip is not the work. Before calling a branch absorbed, empty, or
obsolete, check all of:

- commits reachable from the ref but not from the destination
- commits not on the remote
- a dirty index or worktree checked out at that ref, including untracked source
  files; ignore dependency directories unless the user asks about them
- occupied worktrees, including detached ones, whose files are not in the
  destination

If the tip is already in the destination and the worktree is dirty, status is
the uncommitted work. The recommendation is `keep`, or a later merge after that
work is committed. It is not "already integrated" and it is not safe to delete.
Compare the dirty diff with any proposed integration result, and name files that
never made it in.

A clean ancestor of the destination needs one line: already in the destination.
Distinguish ancestry, patch equivalence, and behavioral equivalence only for
work you might still integrate or call obsolete. Squash-merged work can lack
ancestry. Reachable work can have been reverted. Do not paste the same
equivalence paragraph onto every absorbed ref.

Discover the destination instead of assuming `main`. Missing remote access or
shallow history limits conclusions. Do not force unrelated histories together
or fetch indiscriminately to fill gaps.

## Group and order

Give every candidate that still needs a decision a disposition backed by the
checks above: integrate into a named group, keep separately, already in the
destination, or obsolete. Keep confidence and execution progress separate from
that decision. Obsolete is not permission to delete or rename.

Group by outcome, semantic dependencies, compatibility, and useful review or
release boundaries. Shared files do not prove duplication. A shared base does
not prove dependency. Mutually exclusive implementations need a choice. Do not
combine unrelated work because it merges cleanly.

Order prerequisites before consumers. Account for ancestors already included in
a later commit; do not replay them. Merging a child imports its unmerged
ancestors. If that brings in work the decision excluded, say so in the row and
do not merge the child as-is. Resolve a dependency cycle as one justified unit
or a corrected model.

Prefer whole-branch merges where repository policy permits. Selective replay or
squash needs a reason and an account of omitted work and provenance. Do not
rewrite source branches merely to simplify the graph.

## Execute and resume

Read [execution and recovery](references/execution.md) before mutations or
resumption. Use that procedure to maintain a separate run log for the next agent.

Preserve input commits and verified checkpoints with run-owned recovery refs.
Work only in the designated integration workspace. Leave dirty and occupied
source worktrees intact.

Before each operation, compare the recorded inputs, destination, and accumulator
with actual state. Reconcile moved refs and invalidate affected plans and checks.
Integrate one planned step at a time. Resolve mechanical conflicts against both
sides' intended behavior. Ambiguous behavior or an unexplained check failure
blocks that group; independent groups may continue. Do not use wholesale "ours"
or "theirs" resolution, retry without new evidence, or add unrelated feature
work to make the integration pass.

Validate interactions after clean merges: focused checks at meaningful steps,
then cumulative checks on the final result. Record skipped or unavailable checks
and baseline failures. A successful Git command does not prove the intended
behavior survived. Preserve a blocked result and its recovery evidence.

## Hand off

Update the same decision in place. State the resulting ref and commit, which
steps landed, which source each step replaced, and which unique work is still
uncommitted or unpushed outside the result. Name superseded branches and the
commit that replaced them. Link the resume log instead of pasting it.

Distinguish prepared locally, published, integrated into the destination, and
cleaned up. Keep source branches and recovery refs unless disposal is
authorized. When the user asks to mark completed branches rather than delete
them, use the prefix they choose. Do not invent a repository-wide scheme.

Use `code-review` for substantive correctness investigation, `project-flow-map`
when a dependency visualization helps, and `change-workflow` for later
review, publication, or release when those skills are available. Pass the
decision and its evidence. Use `fork-relay` only for an actual fork or upstream
update.
