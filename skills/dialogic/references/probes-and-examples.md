# Probes and examples

Use a question because an observed uncertainty makes its answer useful. Do not administer this file as a questionnaire. Prefer concrete examples over generic requests to be clearer or think harder.

## Choose the next probe

| Uncertainty | Probe | Evidence or decision it should produce |
|---|---|---|
| Purpose | What should this reader or user understand or do differently afterward? Where does the artifact enable that? | A purpose that can be checked against the actual content or behavior |
| Mechanism or argument | Walk this specific input or premise through to the outcome. Which step makes the difference? | A trace or inference with the missing link exposed |
| Hidden assumption | What must already be true here, and where is that guaranteed or communicated? | An explicit precondition, supported guarantee, or needed revision |
| Missed case | What happens if this input is empty, this dependency fails, or this reader rejects that premise? | A relevant boundary case and its intended handling |
| Counterevidence | What observation would make this claim false or favor the alternative? | A disconfirming check or a narrower claim |
| Necessity | If we remove this layer, paragraph, slide, or option, which current requirement fails? | A concrete reason to keep it or a safe simplification |
| Alternatives | Could the same case work with fewer concepts? What would that lose? | A comparison tied to actual constraints |
| Communication | Without the explanation we just heard, what would a new reader infer here? | A durable wording, naming, structural, or interface correction |
| Transfer | How would the revised artifact handle this related case we have not discussed? | Evidence that the new understanding generalizes beyond the rehearsed example |

Ask a probe once if its answer is decisive. Do not keep requesting justification for a verified tradeoff. When a factual answer is accessible in the artifact or a source, inspect it before burdening the author.

## Adapt to the medium

**Software:** trace input, state, dependencies, failure behavior, and observable output. Inspect relevant callers and existing invariants. A retry, cache, abstraction, or fallback earns its complexity through a current requirement. Keep tests independent of the explanation: expected behavior comes from the requirement, not merely from what the implementation happens to do.

**Writing:** trace claim, evidence, warrant, objection, and takeaway. Ask whether the evidence supports the stated strength and scope. Preserve useful ambiguity in creative writing and the author's position; a reviewer disagreeing with a value judgment does not make it incorrect.

**Presentations:** trace what the audience knows before a slide, what the slide adds, and what decision follows. Distinguish a live talk from a standalone deck: speaker explanation may belong in notes for one and on the slide for the other. Check axes, denominators, ordering, legibility, and whether the conclusion survives the actual time available.

**Designs and plans:** walk a user or operator through the normal path and a consequential failure or exception. Probe ownership, dependencies, decision points, and recovery. Distinguish unknown feasibility from an established defect; do not turn an exploratory sketch into a full specification without need.

## Worked dialogue: software

**Artifact:** a function described as returning the newest message uses `messages[-1]`.

**Reviewer, before explanation:** The implementation returns the last list element. The name promises recency, but I cannot see an ordering guarantee.

**Explainer:** The normal caller supplies messages in timestamp order. For timestamps `[10, 20]`, it returns the message at `20`.

**Reviewer:** Where is that ordering enforced for every caller? What should happen with no messages?

**Explainer:** Another caller supplies import order, so the name overstates the behavior. The function's existing contract permits an empty list and expects no result. I will select the maximum timestamp and return `None` when empty.

**Revision and verification:** inspect callers for required tie behavior; preserve it in the selection rule. Check shuffled input, empty input, and tied timestamps against the contract. The reviewer predicts the result for a new shuffled example before running it. Do not add sorting infrastructure when a direct selection suffices.

## Worked dialogue: writing

**Artifact:** “The pilot proves the new process improves retention.” The linked report describes a short voluntary survey with no comparison group.

**Explainer:** Participants reported finding the new process useful, which motivated the retention claim.

**Reviewer:** The report measures reported usefulness, not retention. What measured outcome supports the stronger claim?

**Explainer:** None in the report. I will state what the survey measured and name retention as an outcome still to evaluate.

**Revision and verification:** replace the unsupported inference with a faithful survey claim and an explicit evaluation need. Check the report's population, wording, and limitations; inspect later recommendations for dependence on the old claim. Keep the useful participant observations.

## Worked dialogue: presentation

**Artifact:** a standalone decision deck shows “Errors down 40%” with no baseline, period, or denominator.

**Explainer:** There were 50 errors before and 30 after; the presenter usually explains that.

**Reviewer:** Does the comparison use the same traffic volume and time window? What can a reader establish without the presenter?

**Explainer:** The time windows match, but traffic totals are missing. I can substantiate counts, not rates. I will label the slide as counts with the dates and note the missing rate comparison.

**Revision and verification:** update the title, labels, source, and recommendation where the rate inference mattered. Verify the counts and windows against the supplied data; render the slide and check that the qualifier is legible. Keep the rate claim open until traffic data is available rather than inventing denominators.
