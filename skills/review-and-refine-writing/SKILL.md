---
name: review-and-refine-writing
description: Refine essays, articles, and substantial prose through independent fresh-agent reviews, unprimed purpose checks, substantive revision to diminishing returns, a copy-edit compression pass, and calibrated comparative scoring. Use when the user requests a multi-reviewer writing pass or this full editorial cycle; ordinary proofreading does not need this workflow.
---

# Review and refine writing

Automate editorial logistics; keep consequential choices open to the author. Preserve the author's voice and approved choices. A newer or shorter draft is not necessarily better.

## Establish the draft

Read the current draft and applicable repository instructions. Save an immutable baseline before editing. Identify explicitly approved constraints such as title, opening, audience, length, and publication destination. Do not invent an intended purpose to prime reviewers.

Ask concise questions when missing context would materially change the work: audience, a disputed factual premise, competing purposes, or a revision that would change the author's position. Explain the tradeoff and offer concrete options where useful. Continue independent work while awaiting answers; do not treat silence as approval for a substantive change of position. Routine file names, snapshots, formatting, reviewer dispatch, and checks need no confirmation. If a reasonable assumption suffices, state it and proceed.

Keep artifacts bounded: baseline, substantively revised draft, compressed candidate, and one review report alongside the final document. Follow local placement conventions. Record source paths so relative links in snapshots are interpretable. Do not install, commit, push, or publish merely because the editorial work is complete.

## Independent review

Show the user the neutral prompt framing before dispatch; do not wait for approval unless requested. Use two fresh agents by default, with no conversation history, prior reviews, intended-purpose statement, or version rankings. Give each only the same draft and review instructions. They may inspect linked sources to verify specific claims. If fresh agents are unavailable, disclose that limitation; a self-review is not independent review.

Suggested prompt:

> Review this article as a fresh reader. Read only the supplied draft, plus linked sources if needed to check a claim. Assess argument, accuracy, clarity, structure, voice, and economy. Identify concrete weaknesses with quoted anchors, their effect on a reader, and the smallest useful remedy. Distinguish substantive defects from optional preferences. Say what should be preserved. Do not manufacture a quota of criticisms, rewrite the article, or assign scores yet. Report any verification you did and material claims you could not verify.

After each review is complete, ask that same reviewer separately:

> What is this article trying to accomplish, for whom, and what should a reader think or do differently afterward? Infer this from the article alone. Where is that purpose unclear?

Save both responses or faithful summaries labeled by reviewer. Purpose convergence is evidence of legibility, not proof the argument is correct. Disagreement may reveal either ambiguity or productive breadth.

## Revise until further review has little value

Adjudicate findings rather than counting votes. Verify factual objections against suitable sources; distinguish source claims from the essay's interpretation. Accept, reject, or defer each material finding with a short reason. Preserve strengths and explicit author choices. Ask the author when a remedy requires choosing between materially different theses or values.

Make substantive edits, then obtain a fresh review of the revised draft when those edits warrant another pass. Keep later reviewers unprimed. Reuse the separate purpose question. Repeat only for unresolved or newly introduced substantive problems; wording and flow changes that preserve the argument do not require another round.

Questions are warranted when a remedy changes the central claim, recommended action, audience, or value judgment. If that choice remains unanswered, finish claim-preserving work and deliver the current draft with concrete alternatives; do not repeatedly ask or silently choose a new thesis.

Stop when remaining suggestions are preferences, duplicate resolved points, or yield small gains at a comparable cost to voice, precision, or flow. State the evidence for diminishing returns. Do not declare convergence while a consequential factual error or incoherent argument remains; resolve it, narrow the claim, or disclose the blocker. Reader disagreement alone is not a defect to eliminate.

## Compress, then compare

When available, use the optional `use-a-rubric` skill for consistent
comparisons, missing evidence, and preference-dependent rankings. Preserve this
workflow's qualitative-first review, scoring stage, and writing-specific scale.

Freeze the substantive revision. Perform your own copy-editor pass: remove repeated conclusions, empty transitions, unnecessary qualifications, and sentences doing no new work. Preserve uncertainty, accessibility considerations, attribution, useful examples, and the author's cadence. No percentage reduction target. Check that cuts have not changed claims or broken links.

Score only after the qualitative review and diminishing-returns decision, so ratings do not drive endless polishing. Use the same rubric and scale for baseline, substantive revision, and compressed candidate. Default criteria: argument rigor, factual grounding, clarity, structure, voice, economy, and effectiveness of purpose. If the user already established a rubric, reuse it exactly or disclose that it cannot be recovered. Define any weighting before scoring; an unweighted matrix needs no overall winner.

Use an anchored 1–10 scale: 3 = major defects; 5 = serviceable but substantial work remains; 7 = strong with meaningful weaknesses; 9 = excellent with only small gains available; 10 = exceptional, not merely the latest draft. Scores are editorial judgments, not measurements. Prefer whole numbers and explain close calls rather than implying decimal precision. Name who assigned the scores; do not present your ratings as reviewer consensus. Unknown factual grounding stays explicitly unverified rather than receiving an invented confidence score.

Choose the best draft for the author's purpose. Combine strengths only when compatible; retain an older passage or version when it works better. If making a synthesis after scoring, verify it and include it in the comparison rather than assuming it wins. Reopen review only if compression or synthesis materially changes the argument.

## Deliver and verify

Check the final diff, approved wording, link integrity, and all material review dispositions. Use appropriate factual checks, not software tests for prose. Report the final file, comparative matrix, meaningful remaining tradeoffs, and checks skipped. Keep full reviewer transcripts and iteration details in the report rather than flooding the user. Leave explicit space for the author's questions or disagreement without requiring another approval round.
