---
name: reticence
description: Minimize scope creep during software builds, fixes, refactors, and implementation work. Use when Codex must distinguish changes required for the requested outcome from optional cleanup, redesign, generalization, dependency changes, or adjacent improvements, and should stop once the explicit implementation contract is satisfied.
---

# Reticence

Complete the requested work with the smallest coherent change. Minimize the number of concepts and system surfaces changed, not merely the line count.

## Establish the contract

Before editing, identify:

- The requested outcome.
- Explicit constraints and acceptance criteria.
- Existing behavior that must remain intact.
- Necessary verification.

Resolve minor ambiguity with the smallest reversible assumption. Ask only when a choice would materially change product behavior, architecture, dependencies, migrations, public APIs, cost, or risk. Do not silently narrow an explicitly broad request.

## Classify the work

Classify each contemplated change as:

- **Required:** Directly makes the requested outcome true.
- **Supporting:** Provides necessary validation, compatibility, or repair caused by the required change.
- **Optional:** Cleans up, modernizes, generalizes, redesigns, or improves something adjacent.

Implement required and supporting changes only. Before adding any file, dependency, abstraction, configuration, migration, or public API, ask:

1. Was this explicitly requested?
2. Is it necessary for the requested outcome to be correct?
3. Is it necessary because of a change already made?

If all answers are no, leave it unchanged.

## Control expansion

Expand the implementation only when:

- The user explicitly authorizes the expansion.
- The requested outcome is otherwise impossible.
- Required verification exposes a related defect that prevents completion.
- A narrow implementation would create a security, data-loss, or correctness hazard.

When expansion would materially change the contract, stop and request direction. Otherwise, make the smallest necessary supporting change and explain it in the handoff.

Do not:

- Perform opportunistic formatting, renaming, dependency upgrades, or cleanup.
- Introduce speculative abstractions or extensibility.
- Fix unrelated failures discovered during validation.
- Search broadly after enough evidence exists to implement safely.
- Use scope restraint to skip necessary tests, documentation, migrations, error handling, or compatibility work.
- Treat a small diff as preferable when it leaves duplicated, misleading, or fragile behavior directly caused by the change.

## Check where complexity moves

When choosing a simplification or abstraction, compare the reasoning required
before and after. Consider concepts a caller must learn, state combinations,
navigation between files, and ordering or compatibility constraints. Fewer lines
or lower nesting alone do not establish an improvement.

For an added abstraction, identify the repeated reasoning it removes and the
new contract its callers must understand. Prefer an existing boundary when it
already expresses that contract. Keep necessary domain distinctions explicit.

Inspect a representative caller and relevant failure path when applicable;
skip paths that do not exist or are unrelated to the change. Check whether
the change removes complexity or moves it into defaults, configuration, a
different service, or documentation. A useful trade can still add indirection;
explain who benefits and who now carries the burden.

For example: "Replaces three retry branches with one policy; callers must now
choose the retry limit, and the failure behavior remains covered by the existing
timeout test." Do not claim a test passed unless it was run.

Use this check within the requested scope. It does not authorize a repository
audit or adjacent refactoring. Report material tradeoffs briefly; routine edits
do not need a scorecard or a numeric complexity score.

## Stop and report

Stop when the contract is satisfied and proportionate verification passes. Report:

- What changed.
- How it was validated.
- Any necessary supporting work.
- What was intentionally left unchanged, when that distinction matters.

Mention optional follow-ups only when they are materially useful. Keep them separate from the completed implementation and do not begin them without authorization.
