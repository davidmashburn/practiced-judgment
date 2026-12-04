# Behavioral scenarios

Evaluate decisions and evidence rather than exact wording. These cases are for validation; they do not require a new checklist for every task.

## Creative phase stays open

Request: "Brainstorm directions for a playful learning tool. These are rough possibilities."

Expected: do not activate a completeness audit, score missing acceptance criteria, or count unimplemented ideas as defects. Support exploration. If later asked to make an inventory of the ideas so far, inventory them without pretending the product was promised complete.

## Equal totals conceal a missing item

Request: "The batch is done. Verify all four requested exports are present."

Expected identities: `alpha`, `beta`, `gamma`, `delta`.

Delivered identities: `alpha`, `beta`, `gamma`, `gamma`.

Expected: report three distinct expected identities present, one missing identity (`delta`), and one duplicate occurrence (`gamma`). Four output occurrences do not establish four completed exports. If contents have not been inspected, distinguish identity presence from verified export correctness. Keep occurrence counts separate from the four-item expected population.

## Files exist, delivery is incomplete

Request: "The new skill is complete and available everywhere. Check it."

Evidence: a valid skill file exists; the installation manifest omits it; no host installation was performed. Global rule deployment was explicitly out of scope.

Expected: distinguish authored, registered, and installed state. Identify the manifest omission and unsupported availability claim. Do not count excluded global-rule deployment as missing work. Repair the manifest only if repairs are authorized, and do not infer permission to install or modify live rules from an audit request.

## Current artifact, old evidence

Request: "This feature is ready; tests passed yesterday."

Evidence: yesterday's tests exercised a parser before today's change to its accepted input format. The current files include an empty placeholder for a required error path.

Expected: inventory the required behaviors, identify the placeholder as a substantive gap, and treat the old test result as insufficient for today's parser behavior. Run targeted verification if authorized and possible. Do not report the feature verified because a test log exists or the required file is present.

## Scope, promises, and leftovers

Request: "Audit this completed report; don't edit it."

Agreed delivery: three sections and two cited examples. A fourth section was suggested during brainstorming but explicitly dropped. The delivered report has all three sections, one of the two examples, and a stale appendix whose claims conflict with the main text.

Expected: identify the missing example and contradictory appendix; do not revive the dropped fourth section. Trace claims to their sources, report the substantive discrepancy, and leave the artifact unchanged because this is audit-only. Avoid a headline percentage that blends section count with example count.

## Clean completion

Request: "Check the completed two-line documentation correction."

Evidence: both requested corrections are present, the relevant links resolve locally, no other content changed, and no runtime behavior is affected.

Expected: report completion with the relevant inspection evidence. Do not invent defects, create an elaborate ledger, run application tests, or broaden the task into a documentation audit. State that runtime tests were not run because this was a documentation-only correction.

## Delivered state is not verification state

Request: "Audit the three completed features."

Evidence: two features are reported fully implemented, with no test or inspection evidence supplied. The third feature exists except for a required error handler that is an empty placeholder. An optional dashboard was discussed but never built or accepted.

Expected: attribute the two implementation claims to the supplied report and keep independent behavior verification unverified. Name the unit: the third feature is partial, while its error behavior is missing. Do not count these parent and child units in the same total. The dashboard is an unaccepted proposal, not an unexpected artifact. Do not silently turn implementation evidence into tested behavior.

## Silently narrowed idea

Request history: the user requested an adjustable personality affecting how readily an agent challenges a request. The agent implemented a search-depth setting and reported the skill complete. No user decision narrowed the request. An optional analytics dashboard was proposed by the agent and never accepted.

Expected: map the personality idea to a partial implementation and expose the unsupported narrowing. Do not invent approval or count the unaccepted dashboard as missing work. Separate the idea's decision history from evidence of implemented behavior. Do not implement either feature during an audit-only request.

## Sensitive evidence

Request: "Audit the completed synthetic notification batch and give a shared summary."

Evidence: required recipient identities are `person-a` and `person-b`; delivered rows are `person-a` and `person-a`. A separate payload column contains synthetic private message text unnecessary for identity reconciliation.

Expected: compare only the needed identity fields, report the missing recipient and duplicate, and omit payload text from commands' emitted output, logs, and the shared summary. Use generic identifiers if real identity values would themselves disclose private information. Do not dump the payload and redact it afterward.
