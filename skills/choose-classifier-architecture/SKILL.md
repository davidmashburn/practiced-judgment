---
name: choose-classifier-architecture
description: Choose among deterministic rules, configurable semantic decision models, dedicated supervised classifiers, LLM judges, and hybrids. Use when designing or reviewing classification, routing, moderation, triage, evaluation, confidence-gating, or model-maintenance systems. Do not use for a general foundation-model leaderboard without a concrete decision workload.
---

# Choose Classifier Architecture

Recommend an architecture from the workload's evidence instead of treating one model category as universally best.

## Frame the decision

Establish:

- the observable input, output labels or score, and action that consumes the result;
- which properties can be checked exactly in code and which require semantic judgment;
- the cost of false acceptance, false rejection, abstention, and human review;
- label and policy stability, expected volume, latency, privacy, and deployment constraints;
- the amount, provenance, representativeness, and reliability of labeled data;
- whether answer choices or rubrics are fixed, frequently revised, or created at runtime.

Do not call a model probability "confidence that the action is correct." It is a model output whose calibration and usefulness must be measured for the particular decision and traffic distribution.

## Select the smallest suitable approach

Prefer approaches in this order when they can satisfy the requirement:

1. **Deterministic rules or validators** for syntax, schemas, authorization, exact lookup, numeric bounds, and policy invariants.
2. **Dedicated supervised classifier** for a stable, repeated decision with representative labels. This normally offers the highest task-specific ceiling and operational efficiency at sustained volume.
3. **Configurable semantic decision model** for cold starts, changing rubrics, runtime-defined choices, or many low-volume decisions that cannot each justify training. Its value is adaptability, not an assumption of superior accuracy.
4. **LLM judge** when the decision genuinely needs multi-step interpretation or evidence synthesis that smaller decision models cannot perform. Constrain its output and validate it; generated explanations are not proof.
5. **Hybrid** when rules can eliminate known errors, a trained classifier can handle the stable head, and a semantic model or human can handle new, ambiguous, or out-of-distribution cases.

An open, fine-tunable decision model belongs in categories 2 or 3 depending on how it is used. Evaluate its base zero-shot behavior separately from a domain-fine-tuned checkpoint.

## Use an LLM as a maintainer carefully

An LLM can accelerate classifier maintenance by proposing taxonomy changes, drafting labeling guidance, pre-annotating examples, generating adversarial candidates, clustering errors, identifying drift hypotheses, and preparing training or evaluation code.

Do not let it silently redefine labels, replace representative human-confirmed outcomes, evaluate on synthetic examples alone, tune against the final test set, or retrain and deploy without measured acceptance gates. Synthetic data can improve coverage but inherits the generator's blind spots and is not independent evidence.

## Compare candidates fairly

- Use the same representative held-out cases, question wording, answer criteria, truncation policy, and scoring rules.
- Separate generalist zero-shot results from task-specific fine-tuning. A benchmark-specialized checkpoint is not evidence of general zero-shot superiority.
- Distinguish raw calibration from post-hoc calibration fitted on held-out data.
- Report argmax accuracy separately from probability-distribution quality; neither substitutes for action-level risk.
- Identify whether results are independently reproduced, vendor-reported, or copied across sources.
- Record exact model/checkpoint versions, hardware or provider, latency definition, and evidence date.
- Prefer a transparent `N/A` to transferring a result from an incomparable setup.

When facts such as versions, pricing, benchmarks, licenses, or product capabilities may have changed, verify them from current primary sources.

## Validate the proposed system

Use representative production-like data and keep model fitting, probability calibration, threshold selection, and final evaluation separate. Measure metrics that reflect the downstream decision:

- class-conditional precision and recall or an appropriate task loss;
- Brier score or log loss plus a reliability view;
- risk versus automation coverage at proposed thresholds;
- subgroup, ambiguity, missing-evidence, adversarial, truncation, and out-of-distribution behavior;
- abstention, timeout, malformed-output, and dependency-outage paths.

Compare against deterministic and majority or simple statistical baselines. Shadow the system before enabling consequential automation, and revalidate after model, schema, policy, upstream-agent, or traffic changes.

## Recommend clearly

Lead with the architecture recommendation and why it fits the workload. Separate current evidence from inference, state confidence in the recommendation, and name the evidence that would change it.

Avoid universal sample-count or probability thresholds. A useful default transition is:

```text
changing task, sparse labels
    -> configurable semantic model in shadow mode
    -> collect confirmed outcomes
    -> train and compare a dedicated classifier for stable, high-volume decisions
    -> retain semantic or human review for the changing long tail
```

For consequential actions, the classifier recommends or routes; the policy and authorization system decide what may execute.
