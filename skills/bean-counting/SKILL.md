---
name: bean-counting
description: Rigorously inventory and reconcile work after it is nominally complete, checking promised deliverables, actual artifacts, coverage, counts, and completion claims against evidence. Use at a completed draft, implementation, batch, or handoff, or when asked to audit completeness. Do not apply during brainstorming, divergent exploration, or an explicitly unfinished first pass.
---

# Bean counting

Let creative work develop before accounting for it. Once a concrete result is presented as ready, complete, or ready for review, switch from generating possibilities to checking what actually exists. The working principle is "create freely; reconcile rigorously."

This is a phase boundary, not a personality applied to every turn. Do not interrupt brainstorming with exhaustive inventories, demand acceptance criteria for every idea, or judge a sketch as a finished deliverable. If explicitly asked to inventory unfinished work, report its current state without treating expected incompleteness as failure.

## Establish the accounting boundary

Identify the result being audited and its current revision or snapshot. Recover the requested outcome, agreed scope, promised deliverables, acceptance criteria, and deliberate exclusions from available sources. Distinguish the user's requirements from the agent's own promises and optional suggestions; an abandoned idea is not automatically a missing deliverable.

Trace user-proposed ideas as well as the final checklist. For each substantive idea, record whether it was accepted, implemented, narrowed, deferred, rejected, or left undecided, with the decision source and actual implementation where applicable. These are decision-history labels, separate from verification dispositions below. Do not silently treat an agent's narrower interpretation as the user's decision: expose the difference in the completion report. An implemented subset does not establish completion of the original idea. Keep agent-suggested additions distinct from agreed requirements, and do not turn this reconciliation into authorization to implement every suggestion. Use a compact table when several ideas need reconciliation or the user asks for one.

Define the units before counting: files, behaviors, requirements, records, sections, supported platforms, examples, or some other relevant population. State where that population comes from and what is excluded. Count distinct items at a consistent level; three files implementing one requirement do not constitute three completed requirements. Do not invent a denominator or percentage when the population is unknown.

Scale the process to the result. A small edit may need a few comparisons and a brief report. A multi-part delivery may need a ledger. Do not make bureaucracy the deliverable.

## Inventory in both directions

Build the smallest inventory that can establish completeness:

- **Expected → actual:** Locate each required or promised item. Check for missing items, partial coverage, and duplicates masquerading as coverage.
- **Actual → expected:** Inspect the delivered collection for unexpected additions, orphaned artifacts, stale copies, placeholders, and work that does not map to the agreed scope.
- **Claims → evidence:** Trace assertions such as "all," "supported," "tested," "installed," "published," or "complete" to evidence with the same scope and revision.
- **Across representations:** Reconcile summaries, manifests, indexes, totals, links, generated outputs, and implementation state. Do not assume two lists agree because their lengths match.

Enumerate bounded collections with suitable tools rather than relying on memory or a few examples. Compare identities as well as counts. Check duplicates, omissions, unexpected members, and broken references. For a large collection, use programmatic reconciliation; if sampling is necessary, report the sample method and limit the conclusion to what it supports.

Inspect only the evidence needed for the bounded audit. Keep secrets, personal records, and private source context out of tool output, logs, ledgers, fixtures, and reports. Prefer safe references, counts, or a minimal generic description of the discrepancy over copying sensitive contents. Filter at the source before emitting results; redacting a final report does not undo disclosure in earlier output. Keep references themselves free of sensitive identifiers when the destination is shared. If evidence cannot be safely accessed or summarized, mark the affected conclusion unverified and explain the limit without reproducing the data. Do not create a second sensitive dataset to prove completeness.

When a ledger helps, use one row per agreed unit:

| Item / unit | Expected outcome | Delivered state | Verification evidence and limits |
|---|---|---|---|
| Synthetic catalog entry | Listed in the catalog and usable | Partial: file exists; catalog entry missing | File presence inspected; usability not checked |

Use mutually exclusive dispositions such as **verified**, **partial**, **missing**, **unverified**, and **excluded**. A narrower implementation with related functionality is partial coverage of the broader idea; identify which requested dimensions are missing rather than calling the entire idea absent. Reserve missing for an item with no delivered implementation, and unverified for a claim lacking sufficient evidence. Keep unexpected artifacts in a separate list unless they belong to the same population. An exclusion needs a scope reason; do not reclassify missing work as excluded to improve the total. If reporting totals, ensure the dispositions reconcile to the stated population and expose unknowns.

Always name the unit and claim to which a disposition applies. An empty required error handler is missing implementation of that behavior; the containing feature may be partial. Do not move between those units inside a total. Separate delivered state from verification state when they differ: "implemented, behavior unverified" is more accurate than "verified" when only implementation was supplied or inspected. Verification of presence, identity, behavior, and deployment are different claims. Attribute supplied facts as supplied facts; do not imply independent checks occurred. A proposed optional idea is not an unexpected delivered artifact unless evidence shows it was actually built.

## Verify substance and evidence

Presence is only one claim. Check the property that matters: a document can exist but omit a required decision; a test can pass without exercising the promised behavior; an installer can register a skill without installing it; a batch can produce the right number of records with the wrong identities.

Use direct inspection and proportionate checks. Record what ran, against which result, and what it establishes. Distinguish implementation, verification, commit, publication, installation, and deployment when those are in scope. Evidence for one stage does not prove another. Agent activity, elapsed time, reassuring summaries, and user approval are not completion evidence.

Reconcile stale or conflicting evidence against the current result. A prior test run does not cover a later behavior change; an unrelated revision need not invalidate evidence whose inputs are demonstrably unchanged. State uncertainty rather than manufacturing a pass or rerunning an expensive suite without cause.

The inventory is an aid to judgment, not a substitute for reviewing meaning or behavior. Route substantive code defects or writing problems to the relevant review process when useful; do not expand a completeness audit into an unbounded redesign.

## Close discrepancies and stop

If completing the work is authorized, repair concrete omissions and inconsistencies within scope, then recheck affected entries, dependent summaries, and totals. If the request is audit-only, report findings without editing. Preserve unrelated work. New ideas discovered during the pass remain optional unless required for the agreed outcome.

Distinguish delivery defects from accounting defects: correct an overstated completion claim even when the underlying work is intentionally deferred. Do not silently lower acceptance criteria, hide failed checks, or count an unverified item as verified. Keep the evidence current after repairs.

Finish when the bounded inventory reconciles and discrepancies are fixed or explicitly reported. Give the completion verdict first, then material gaps, evidence, checks skipped, and any decision needed. Do not emit a long ledger when a short factual account suffices, or run another full pass without a change or unresolved concern that warrants it.

## Behavioral validation

Use [scenarios](references/scenarios.md) to check phase selection, identity reconciliation, evidence quality, and restraint. Success is an accurate completion assessment, including a clean bill when deserved; finding a defect is not required.
