# Universal Prompt Engineering

A reusable prompt-engineering skill for creating, auditing, rewriting, verifying, and testing prompts across domains.

## What it does

- Turns vague requests into clear task specifications.
- Audits prompts for clarity, completeness, consistency, feasibility, safety, and efficiency.
- Rewrites prompts while preserving the user's intent.
- Adds output contracts and measurable acceptance criteria.
- Creates test cases for normal, incomplete, edge, and adversarial inputs.
- Distinguishes a desk review from actual testing and validation.

## Repository structure

```text
universal-prompt-engineering/
├── SKILL.md
├── skills.md
├── README.md
├── LICENSE
├── examples/
│   ├── prompt-audit.md
│   └── prompt-creation.md
└── tests/
    └── validation-checklist.md
```

`SKILL.md` is the conventional uppercase filename used by many agent-skill systems. `skills.md` is included because some workflows explicitly expect that filename. Keep whichever filename your target platform requires.

## Quick start

1. Copy `SKILL.md` (or `skills.md`) into the skill directory supported by your AI tool.
2. Ask the agent to audit, create, rewrite, or test a prompt.
3. Provide the task context and any required source material.
4. For important prompts, run the test cases and record observed results.

## Example requests

- "Audit this prompt and return a corrected version."
- "Create a reusable prompt for analyzing student performance data."
- "Check whether this prompt is feasible with the tools available."
- "Build normal, edge-case, and adversarial tests for this agent prompt."

## Validation status

This repository provides a review framework and test checklist. It does not claim that any prompt has been empirically validated for every model or task. Test prompts in the actual target environment.

## License

MIT. See `LICENSE`.
