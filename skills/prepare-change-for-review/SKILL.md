---
name: prepare-change-for-review
description: Prepare a code change for human review by resolving explanation gaps in the appropriate artifacts and choosing a useful reading path. Use when asked to make a change understandable or ready for a reviewer; a tour is optional. Focused code review, proofreading, or explicit tour creation can use their own skills directly.
---

# Prepare a change for review

Help a reviewer understand and evaluate the consequential parts of a change
without maintaining the same explanation in several places. A successful
workflow might produce **no tour at all**. A synthetic review branch is a
first-class option, either as a standalone comparison or accompanied by a tour.

This skill owns review preparation within an existing task or `change-workflow`.
It composes optional authoring and review capabilities; it is not a Bygone
requirement or a promise that a change is correct. The enclosing workflow owns
publication, reviewer requests, CI follow-through, and release coordination.

## Establish the task

Identify the intended reviewer, the change and revisions, and the question or
decision they need to resolve. Infer routine context from the request and
repository; ask only when missing information would materially change the work.
Respect an explicitly requested medium, scope, and level of effort.

Reuse the existing change contract, decisions, findings, and check results. Verify
their revision coverage and refresh only affected or stale evidence. Link to the
artifacts that own this information instead of creating another specification or
review ledger. Pass unresolved decisions and validation limits back to the
enclosing workflow; do not restart its planning or publication process.

Keep actors and artifacts clear in requests and reports:

- A **human author** proposes the change; a **human reviewer** evaluates it.
- An **agent** may prepare explanations, inspect code, or perform authorized
  repairs. Say which role it is performing; agent completion is not approval.
- **Implementation code**, **tests/check results**, **maintained docs**,
  **requirements**, **PR explanation**, and a **tour document** are distinct.
- An **agent reply** is conversation text. It does not update a saved document.
- **Bygone** displays evidence and validates tour structure; it does not decide
  correctness, approve changes, or orchestrate this workflow.

## Find the explanation's proper home

Inspect the consequential implementation and relevant tests, then existing docs,
requirements, and the supplied or directly linked PR discussion. Keep discovery
bounded. Trace important claims far enough beyond the diff to test them; do not
assume an author's selected evidence is complete.

Use the existing artifact that owns the information:

- Behavior or obscure implementation belongs in implementation code, with
  appropriate checks. A tour must not compensate for defective code.
- Reusable concepts, usage, and architecture belong in maintained docs.
- Why this change was chosen, tradeoffs, and review context belong in the PR
  explanation or existing design record.
- Desired behavior belongs in the agreed requirement or decision. Flag conflicts
  for the responsible person; do not infer authority from current code.
- A tour, if useful, selects and sequences evidence. It can briefly orient and
  link to other artifacts without becoming another specification or README.

Make the smallest sufficient repair within the existing authorization. For an
unauthorized destination, prepare a concrete proposed edit or report the gap;
do not silently expand scope. A useful answer sometimes needs no artifact edit.
Preparation does not itself authorize commits, publication, PR writes, or messages.

## Check the design before polishing the explanation

For a consequential or difficult-to-explain change, first give a short account of
the intended behavior, which component owns each decision, and why the runtime
changes are necessary. Check that account against the code and representative
scenarios. A no-findings code review does not establish that the design is simple
or its ownership appropriate.

Distinguish missing framing from defective behavior, avoidable complexity, and
an unresolved design decision. Use `dialogic` when probing a concrete uncertainty
would help; routine preparation needs no additional dialogue round. Repair or
flag the substantive gap before investing in a substantial tour. Do not change
requirements or broaden implementation merely to make the narrative easier.

## Choose a reading path

Compare against a credible baseline: clear code, relevant docs, a concise PR
explanation, and an ordinary diff. Try a short reading-order list with code links
when that would answer the reviewer's question.

When file-level diffs obscure what changed, offer a compact symbol summary:
old location/name, new location/name, added/modified/renamed/moved/replaced/deleted,
and the behavioral consequence. Cover relevant top-level declarations by default;
expand only where nested detail matters. Verify correspondence from source and
callers, label uncertain matches, and distinguish a replacement from a pure rename.
Keep full-file context available for registrations and other code outside symbols.

Order the explanation around the reviewer's decisions. A useful default is intent
and ownership, the consequential symbol changes and implementation path, then
tests, documentation, and remaining review or release decisions. Honor a requested
order and surface blocking limitations early. Small changes need no symbol table
or separate sections.

Consider a synthetic review branch when merges from the base branch, unrelated
commits, or interleaved concerns obscure the comparison. It can hold a shared
baseline constant across before, author revision, and proposed revision, or
decompose a change into cumulative conceptual commits. Choose it when cleaner
snapshots would help the reader; do not require a tour to use it.

A guided tour can be worth its preparation and maintenance cost when a reader
would otherwise have to reconstruct a consequential relationship across files,
intermediate revisions, or layers of behavior. Size, agent authorship, or the
availability of Bygone alone is not a reason to produce one.

When the medium is open, say briefly what a tour would add beyond the baseline.
If nothing material, finish without one. When the user explicitly requests a
tour, honor that choice and keep the reading path proportional to the task.

For a tour, select the smallest set of consequential reader questions before
drafting. Default to a short path; put exhaustive case lists and routine
provenance in the documents that own them. Use Salience when available, then
measure and read the whole narrated path, including opening, orientation, and
conclusion, and remove stops that add no distinct understanding. Keep approval
scope, prohibited actions, material failure conditions, and evidence limits
beside the relevant claim even with optional branches closed. Short step bodies
alone do not make the whole path concise.

If producing a Bygone tour, use the available Bygone authoring skill (for example
`generate-bygone-tours`) for its current schema, revision semantics, evidence anchors,
validation, and open command. Do not duplicate those instructions here. If the
skill or toolchain is unavailable, disclose that limit; complete independent
preparation and provide ordinary code links where useful instead of inventing
a tour format or claiming the requested tour is complete.

Choose whether the tour is temporary, a preserved historical walkthrough, or a
maintained explanation based on the task. Committing a tour is optional, and does
not make it the authoritative record. Do not create a persistence framework.

### Synthetic review branch, with or without a tour

Treat the branch as a review artifact, distinct from the author's development
history. Use an isolated worktree and clearly named local refs within the task's
authorization. Preserve the source branch and uncommitted work; creating this
artifact does not authorize pushing it or rewriting the PR.

Pin the source revisions and explain what each synthetic snapshot represents.
For revision comparisons, keep unrelated baseline changes identical in every
panel. For decomposition, build cumulative commits in dependency order, each
answering a useful reviewer question. Retain required dependencies and integration
changes even when they complicate the explanation. Do not invent implementation
changes just to populate a proposed-revision panel.

Verify fidelity before presenting:

- Compare Git trees for snapshots intended to match real revisions exactly.
  For a scoped comparison, verify the included paths and disclose exclusions.
- For a reconstructed baseline, record the source range and transformation;
  replay the isolated change and verify that it reproduces the intended endpoint.
  Inspect conflict resolutions rather than treating a successful replay as proof.
- Verify that a proposed or decomposed final snapshot matches the source proposal
  or final result. Disclose any intentional differences and their reasons.
- Distinguish snapshot equivalence from runtime validation. Reuse test results
  only for equivalent code and dependencies; report untested intermediate stages.

Open the useful two-way or multi-way comparison and provide its exact command,
local refs, and worktree path. Label reconstructed states as synthetic, with
provenance available to the reader. State whether the artifact is local or pushed.
A standalone comparison can complete the task. Add a tour only when narration
would clarify relationships the clean diff still leaves difficult to reconstruct;
anchor it to the synthetic stages and retain links to the real source revisions.

## Evaluate proportionally

Check whether the explanation gives the intended reader a reason to inspect each
piece of evidence and connects outcome, mechanism, and important boundaries.
Remove repeated context without removing reasoning. Distinguish a test definition
from a passing run and supported behavior from intended behavior.

Compose other skills only when their process fits the task and they are available:

- A code-review skill can investigate correctness and merge risk.
- Salience can shape the explanation around the reader's purpose.
- A writing-review skill can refine a substantial explanation when that editorial
  process is warranted or requested.
- A dialogic skill can probe unresolved reasoning through explanation and questions.

Do not run every process by default or make any named skill a dependency. Ordinary
preparation can use direct inspection and a focused revision. When independent
review is warranted and authorized, give the reviewer raw code/evidence as well
as the explanation; repeated agent agreement is not independent verification.

For a material comprehension concern, a concrete prediction or brief teach-back
can reveal what is missing. Label simulated readers as simulations. Resolve the
observed gap rather than seeking scores or ritual approval. Stop when the review
question has adequate support or the remaining evidence/decision is explicitly
unresolved; do not claim readiness merely because checks passed.

## Respond to reader concerns

Separate what should happen, what the explanation says, and what the implementation
does. Investigate before deciding whether the repair belongs in code, docs, PR
rationale, a tour, or the viewer. Several destinations can apply. Do not explain
away a defect or treat an informed design disagreement as confusion.

After authorized repairs, verify changed behavior and affected claims. Update
an affected tour through its authoring skill when it is meant to describe the
new state; preserve the distinction between uncommitted work and pinned evidence.
Report which artifacts changed, decisive checks and omissions, and any decision
still needed from a person. Leave review findings in the established review
workflow, not inside an invented tour-owned approval record.

## Example outcomes

- **Local bug fix:** a human author asks an agent to prepare a retry-limit fix
  for review. Code and a regression check make the behavior clear; the agent
  drafts the missing before/after rationale for the PR. No tour is needed.
- **Cross-file guarantee:** cancellation spans request ownership, retry waiting,
  and cleanup. Docs and PR rationale are adequate, but the relation is hard to
  inspect. An agent authors a short tour linking those locations and the check
  that exercises cancellation; the human reviewer can inspect beyond that path.
- **Misleading explanation:** a reader questions a tour's claim that all failures
  retry. The agent finds that code and agreed requirements retry only transient
  failures. It corrects the tour within scope; it does not change code to fit
  the tour. If requirements were unclear, that would remain a decision to resolve.
