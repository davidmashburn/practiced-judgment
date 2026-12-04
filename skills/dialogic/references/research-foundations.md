# Research foundations

Research consulted on 2026-10-06. The workflow is a practical synthesis; no cited study evaluates this exact skill or establishes its effectiveness across every medium or for AI agents. Separate empirical findings from design choices derived from them.

## Explanation can expose and repair gaps

[Chi, de Leeuw, Chiu, and LaVancher (1994), *Eliciting Self-Explanations Improves Understanding*](https://onlinelibrary.wiley.com/doi/abs/10.1207/s15516709cog1803_3) reports greater learning gains for students prompted to explain an expository text than for a group that read it twice. The publisher's abstract describes a small study of eighth-grade students learning the circulatory system.

**Application:** ask for connections, assumptions, and examples beyond paraphrasing. **Limit:** this supports an educational mechanism, not a universal claim that explaining a draft or implementation makes it correct.

[Rozenblit and Keil (2002), *The misunderstood limits of folk science: an illusion of explanatory depth*](https://cogdevlab.yale.edu/sites/default/files/files/rozenblit%20%26%20keil%20%202002.pdf) found that attempts to provide detailed explanations and answer diagnostic questions exposed overestimated understanding, especially of mechanisms. The paper distinguishes explanatory knowledge from other knowledge domains.

**Application:** require a concrete trace and a discriminating follow-up rather than accepting familiarity with labels. **Limit:** reduced confidence is calibration evidence, not proof of a repaired artifact; the reported effect is not uniform across kinds of knowledge.

## Dialogue must contribute something

[Chi and Wylie (2014), *The ICAP Framework: Linking Cognitive Engagement to Active Learning Outcomes*](https://education.asu.edu/sites/default/files/lcl/chiwylie2014icap_2.pdf), especially its discussion of interactive engagement, distinguishes jointly building understanding from taking turns delivering monologues. Both partners need to contribute substantively; merely having two speakers does not establish productive interaction.

**Application:** the reviewer restates, predicts, challenges, or extends the explanation; the next turn responds to that contribution. **Limit:** applying a human-learning framework to agent review is an inference. Two agents do not guarantee independent judgment or eliminate shared blind spots.

[Project Zero, *Ladder of Feedback*](https://pz.harvard.edu/resources/ladder-of-feedback) structures peer feedback around clarification, identifying value, expressing concerns, and suggestions. Its [Playful Learning Indicator Guide](https://pz.harvard.edu/sites/default/files/Playful%20Learning%20Indicator%20Guide.pdf), page 21, shows the four stages and connects feedback to revision.

**Application:** understand a claim before critiquing it and preserve effective parts while making concerns actionable. **Limit:** this is a practice protocol, not an experiment establishing this skill's effects. Dialogic does not require a praise sandwich or soften a demonstrated defect into a question.

## The improvement belongs in the artifact

[Google Engineering Practices, *What to look for in a code review*](https://google.github.io/eng-practices/review/reviewer/looking-for.html) emphasizes functionality, edge cases, understandable design, and avoiding unnecessary generality. [*How to write code review comments*](https://google.github.io/eng-practices/review/reviewer/comments.html) distinguishes explanations that improve the code from explanations left only in review discussion, and separates required changes from optional suggestions.

**Application:** move necessary context into the artifact, simplify avoidable complexity, and verify behavior. **Limit:** these are software review guidelines; extending them to prose, decks, and plans requires medium-specific judgment. An expert's missing background does not by itself prove bad design.

## Explanation can also mislead

[Kuhn and Katz (2009), *Are self-explanations always beneficial?*](https://www.sciencedirect.com/science/article/pii/S002209650900054X) reports a fourth-grade causal-learning task in which the comparison group performed better on transfer than students who also generated mechanism explanations. The abstract and accessible section snippets suggest that explanation can interfere with learning to read evidence in that setting.

**Application:** keep observations and explanations separate, look for disconfirming cases, and allow an unsupported rationale to be abandoned. **Limit:** this particular task does not establish that explanation is generally harmful; it rules out treating benefit as automatic.

## Operational choices and evaluation

The initial inspection before the defense, small question batches, assignment-level three-cycle default ceiling, and concise issue dispositions are workflow choices, not experimentally validated thresholds. They aim to reduce priming, monologues, and endless polishing. Adjust them when the task provides a concrete reason.

Evaluate success through observable outcomes: a missed case repaired and checked, an unsupported claim narrowed, an unnecessary layer removed without losing required behavior, or a meaning that survives an accurate restatement and contrasting example. A decision to keep necessary complexity or make no change can also be correct. Do not use transcript length, question count, participant agreement, or shorter output as a quality metric.
