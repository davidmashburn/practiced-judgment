---
name: dialogic
description: Refine an artifact through explanation and probing questions between an explainer and reviewer, turning gaps, missed cases, and unnecessary complexity into verified revisions. Use for explanation-driven refinement of writing, software, presentations, designs, or plans, including requests to explain and challenge a draft or implementation. Ordinary proofreading or a findings-only review does not require this dialogue.
---

# Dialogic

Make an **artifact**—a draft, implementation, deck, design, or plan—clearer, simpler, and more correct through explanation and probing questions. Use its specific name in conversation.

Explanation exposes gaps; revision repairs them. Fluency, agreement, and brevity are not evidence of correctness. The improved artifact must work for its audience without the review conversation.

## Establish scope and roles

Read the artifact and requirements. Infer purpose, audience, outcome, and constraints from context; ask only when missing information affects a decision. Establish inspection scope; revise reversibly within it, or propose changes for review-only work. Retain a recoverable baseline through version history or a lightweight snapshot when needed. Keep bookkeeping lightweight; do not create a review workspace or transcript archive by default.

- **Explainer:** explains purpose, mechanism, assumptions, and necessary complexity. Distinguish observed behavior from intent; label reconstructed author intent as inference.
- **Reviewer:** independently inspects meaning and behavior, probes consequential uncertainties, and tests answers against evidence. Distinguish defects from preferences and preserve effective parts.

Honor the user's arrangement. Otherwise the working agent explains and uses one separate, read-only reviewer when delegation is available and permitted. Provide the artifact, requirements, dependencies, and scope; withhold defenses, favored fixes, and prior conclusions for the initial inspection. The working agent owns revisions and adjudication.

Without delegation, use separate explanation and review passes and disclose self-review. For human participation, take the complementary role and exchange short turns. Use the user's actual answers; continue work that does not depend on them.

## Run the dialogue

### 1. Inspect before explaining

The reviewer briefly states the apparent purpose and consequential uncertainties, anchored to specific passages, slides, symbols, or paths. State demonstrated defects directly; do not invent criticism or stage it as a question.

If inspection finds no material issue or uncertainty, give a brief explanation and check a relevant contrasting case against the artifact and evidence. Finish unchanged if no gap emerges; otherwise continue below.

### 2. Explain a consequential slice

Explain the least clear or highest-impact part: purpose, mechanism or argument, assumptions, and a concrete example from input or premise to outcome. Cite supporting material and separate facts from hypotheses. Give an inspectable rationale rather than an internal thought transcript or whole-artifact paraphrase.

### 3. Probe and answer

Ask one to three focused questions per exchange. Resolve ambiguity, discriminate interpretations, expose a missed case, or test whether a part is needed. Follow the answer rather than a fixed checklist. Ask for a trace, counterexample, evidence, or the consequence of removing a layer. Use [probes and examples](references/probes-and-examples.md) for question selection or medium-specific guidance.

The explainer answers with evidence, an example, a necessary tradeoff, or an explicit unknown; acknowledge gaps and propose the smallest useful correction. The reviewer restates the understanding or predicts an unseen case, then checks it against the artifact. An unsupported prediction calls for more evidence or a narrower claim.

### 4. Revise the artifact

For each material issue, briefly record its anchor, consequence, disposition, and check. Accept, reject with evidence, or defer with the missing evidence or decision named. Consolidate duplicates; keep optional preferences optional.

Classify explanation friction before changing the work:

- **Missing or incorrect substance:** repair behavior, argument, evidence, or coverage.
- **Avoidable complexity:** remove, combine, reorder, or rename parts that do not serve current requirements.
- **Necessary complexity or missing audience knowledge:** retain needed distinctions and add a useful example, signpost, interface, or explanation.

Use a concrete case to establish what simplification preserves and could break. Preserve voice, valid exceptions, accessibility, precision, and required behavior; avoid speculative machinery. Put explanations future users need into the artifact, rather than leaving them only in dialogue.

### 5. Verify and re-explain

Check revisions against the original purpose and the triggering case, including regressions from simplification. Use appropriate specialist workflows and checks: software tests/traces, prose sources/claims, slide renders and timed walkthroughs, or design/plan scenarios.

Have the reviewer inspect and restate the changed behavior or argument and check a contrasting case. Re-explain only the changed slice and its consequences.

## Stop and deliver

Default to at most three refinement cycles across the agreed scope, unless the user requests deeper iteration. A cycle is a batch of actual or proposed revisions followed by checks; it may cover several issues or slices. Switching slices does not reset the allowance; question exchanges alone do not consume it. In review-only work, check the evidence for proposed corrections.

Stop earlier when consequential questions are resolved, the artifact supports an accurate restatement and contrasting case, and remaining suggestions are optional or outside scope. Continue only if another cycle can resolve a concrete material issue. At the ceiling or a stall, deliver the best current result with unresolved issues identified.

Deliver the artifact or proposed patch, meaningful changes and reasons, retained tradeoffs/open questions, and checks performed and skipped. Unrun checks and untested effects remain unverified. For consequential conclusions, state confidence and evidence that would change it. Summarize the dialogue unless a full exchange is requested. With a participating human, ask the next focused question when their answer is needed.

Read [research foundations](references/research-foundations.md) for the method's basis, limits, or adaptation. Its cross-medium and agent applications are a practical synthesis, not established efficacy.
