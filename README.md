# Practiced Judgment

Five agent skills for choosing names, challenging drafts, keeping changes in scope, and checking what actually shipped. Install whichever ones fit the work in front of you.

| Skill | When to use it | Try asking |
| --- | --- | --- |
| [Dialogic](skills/dialogic/SKILL.md) | A draft, design, or implementation would benefit from someone probing its reasoning. | “Use dialogic on this rollout plan. Find the assumption most likely to change the decision.” |
| [Naming Things](skills/naming-things/SKILL.md) | You need a shortlist you can explain to the people who will live with the name. | “Name a tool that finds duplicate photos. People need to feel comfortable trusting it with family pictures.” |
| [Bean Counting](skills/bean-counting/SKILL.md) | Work is marked complete and you want to reconcile each promise with evidence. | “Compare this handoff to the original request. Which deliverables can you verify?” |
| [Reticence](skills/reticence/SKILL.md) | A small fix sits next to tempting cleanup. | “Fix the empty-input bug with reticence. Include the regression check.” |
| [Use a Rubric](skills/use-a-rubric/SKILL.md) | You need to decide between plausible options with competing goals. | “Compare these three designs for a keyboard user. Show which tradeoff decides the ranking.” |

## Install

From your project directory, use the skills CLI to choose skills and an agent:

```sh
npx skills add davidmashburn/practiced-judgment
```

To install just Dialogic for Codex:

```sh
npx skills add davidmashburn/practiced-judgment --skill dialogic -a codex
```

For manual installation, copy the chosen directory under `skills/`, including its references, into your agent’s skills directory. Naming Things can also use the companion Use a Rubric skill when both are installed.

## What Dialogic changes

Suppose a rollout plan says, “Stop the rollout if the error rate rises.” A reviewer asks, “If requests stop reaching the service entirely, what would that metric show?” The author realizes the error rate only describes requests the service received.

A revised plan could say, “Advance after 30 minutes only if the canary received at least 1,000 requests and its error rate stayed below 1%. If the sample is smaller, pause and check routing.” The numbers are illustrative. A second reader can now tell what to do when traffic disappears, even if they never saw the review conversation.

## Contributing

Issues and pull requests are welcome. For a skill change, include a small example of the request and the behavior you expected. The maintainer incorporates accepted skill changes into the source library before exporting the next version here.

Released under the [MIT License](LICENSE).
