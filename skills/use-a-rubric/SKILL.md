---
name: use-a-rubric
description: Build and apply evidence-backed rubrics to evaluate, compare, select, or iteratively improve candidates and artifacts. Use when the user requests a rubric, consistent scoring, acceptance criteria, or a structured comparison across competing goals. Supports names, writing, designs, experiments, and other decision tasks; simple factual checks do not need a scoring framework.
---

# Use a Rubric

Make the basis for judgment explicit, apply it consistently, and use the result to
decide what to keep, change, investigate, or reject. A rubric structures judgment;
it does not turn preferences into measurements or missing evidence into facts.

Use the relevant domain workflow for generating candidates, checking facts, running
experiments, or revising artifacts. This skill supplies the evaluation method;
it does not require a panel, a candidate quota, or an improvement loop for every task.

## Establish the decision

Identify the intended outcome, audience, candidates or artifact versions, and
constraints. Include the current baseline when deciding whether a change improves
anything. Distinguish selecting the best available option from deciding whether
any option is acceptable: the highest score can still be inadequate.

Reuse an established rubric when one exists. If it cannot be recovered, say so
rather than silently reconstructing it. Otherwise derive a small set of criteria
from the task. State reasonable assumptions and proceed; ask only when an unresolved
choice could materially change the evaluation.

## Define the rubric before scoring

For each criterion specify what it means, what evidence can support it, and what
different outcomes look like. Choose the lightest useful assessment:

- **Gates:** Mandatory constraints with pass, fail, or unknown outcomes. A failed
  gate cannot be offset by strengths elsewhere. An unknown gate leaves eligibility
  unresolved; it is neither a pass nor a demonstrated failure.
- **Quality dimensions:** Tradeoffs judged with anchored categories or scores.
  Prefer a few distinct dimensions over overlapping synonyms that reward the same
  strength repeatedly. Separate observed measurements from editorial judgments.
- **Preferences:** Audience or user priorities that legitimately affect the choice.
  State whose preferences they are; approval or enthusiasm is not evidence of
  correctness, usability, or quality on another dimension.

A compact rubric can use this shape; omit columns that add no decision value:

| Criterion | Gate or quality dimension | Evidence | Anchors / pass condition | Weight, if used |
|-----------|---------------------------|----------|-------------------------|-----------------|
| Task-specific requirement | Gate | Direct check | Explicit required outcome | — |
| Task-specific quality | Quality | Example, observation, or measurement | Concrete weak / adequate / strong descriptions | Optional |

For a simple judgment scale, 1 = substantial defects, 2 = partly meets the need,
3 = meets it, 4 = strong, and 5 = exceptional can serve as a starting point. Make
the anchors concrete for the criterion before using them. Use an existing scale
instead when specified. Avoid decimals without evidence that supports that precision.

Use weights only when an overall ranking helps the decision. Define priorities,
weighting, thresholds, penalties, and any aggregation rule before seeing scores.
Normalize different score ranges before combining them. Do not count a weakness
twice through overlapping dimensions and penalties. Keep the dimension profile
visible even when reporting a total; it exposes tradeoffs the total can conceal.

Briefly show the rubric and assumptions before applying it. This is not a new
approval gate. If later evidence exposes an omitted requirement or bad criterion,
explain the change, version the rubric, and reassess affected candidates consistently.
Do not change weights to rescue a favored result or compare totals from different
rubrics as if they shared a scale.

## Evaluate evidence, then assign ratings

Inspect the actual candidate or artifact at an identifiable version. For each
criterion, record the observation and rationale before assigning the rating.
Use concrete anchors: quoted passages, task outcomes, source locations, test
results, or measurements. For subjective criteria, identify the judgment and
whose perspective it represents. Plausible explanations are not observed outcomes.

Apply equal scrutiny to user submissions, your own proposals, existing work,
and later revisions. Do not reward authorship, recency, effort, agreement, or
novelty unless the criterion explicitly calls for it. Preserve strengths as well
as defects; do not manufacture criticism to appear independent.

Keep unknown, not applicable, and poor performance distinct. Explain missing
evidence and what would resolve it. Do not substitute zero or a midpoint for
unknowns, or silently renormalize weights for incomplete candidates. Withhold
an overall ranking when missing evidence could reverse the decision, or label a
conditional comparison with its assumptions.

Compare equivalent inputs under equivalent conditions. Keep source versions,
workloads, audiences, and evidence requirements consistent where relevant. For
subjective comparisons, hiding authorship or shuffling candidate order can reduce
anchoring. A separate qualitative pass before numerical scoring can help surface
problems the rubric missed. Neither technique makes self-review independent.

If multiple evaluators are used, give them the same rubric and inputs, and name
who assigned each rating. Investigate consequential disagreements rather than
averaging them away. Disclose unavailable independent evaluation when it matters.

## Decide and improve within scope

Check gates first, then compare the eligible candidates by the relevant dimensions.
Test whether a close ranking survives reasonable changes in uncertain ratings or
weights. If it does not, report the tie or preference-dependent choice rather than
claiming a precise winner. A user can choose a lower-scoring option; record the
accepted tradeoff without retroactively inflating its scores.

When improvement is requested, choose a concrete weakness or uncertainty that
could change the outcome. Revise the artifact or gather discriminating evidence,
then reassess the changed dimensions and any affected gates or regressions. Retain
the baseline and earlier strengths. Score a final synthesis on its own merits;
combining highly rated parts does not guarantee a better whole.

Honor the task's iteration, time, and cost limits. If an open-ended improvement
request has no limit, state a modest bound before starting, such as three revision
rounds. Stop earlier when the requested standard is supported, further rounds add
no material value, or the remaining decision needs unavailable evidence or human
preference. Do not chase a perfect score or expand into unrelated work. Budget
exhaustion is a stopping reason, not evidence that the standard was met.

## Deliver a decision the reader can inspect

Lead with the recommendation or assessment, then give the compact criterion
profile, evidence, and material tradeoffs needed to assess it. For consequential
choices state confidence and what evidence would change the conclusion. Report
unverified criteria, skipped checks, and why an improvement loop stopped. Keep
detailed scoring records with the task's existing artifacts when useful; a short
task may need only a table and rationale in the conversation.

## Adaptation examples

- **Naming:** Treat a required identifier format as a gate; judge clarity,
  memorability, and tone separately. Namespace availability remains unknown until
  checked. Apply the same standards to the user's favorite and generated names.
- **Writing:** Gate on required factual support; judge argument, structure, voice,
  and economy against the audience and purpose. Compare the baseline, revision,
  and compressed draft with one rubric. Shorter prose can lose necessary meaning.
- **Experiments or designs:** Gate on required behavior; compare performance,
  maintainability, and usability with appropriate evidence for each. A faster
  benchmark does not establish easier human use. Gather the evidence that could
  change the choice instead of repeatedly asking for opinions.
