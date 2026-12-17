# GenAI & Agentic AI for SDLC — Investec Participant Guides

Participant study notes, detailed hands-on labs, reference material and exercises for the four-day enterprise bootcamp.

These are participant-facing guides: they contain learning outcomes, setup instructions, commands, ready-to-use Copilot prompts, expected results, validation checkpoints and troubleshooting. The application implementation remains in a separate repository.

## Bootcamp guide map

| Day | Focus | Status |
|---|---|---|
| Day 1 | Agentic AI foundations, requirements-to-specification and C#/.NET implementation | Available |
| Day 2 | Reusable agent skills, skill evaluation, ADO-driven specification generation and validation | Available |
| Day 3 | Foundry-backed C# engineering agents, deterministic orchestration, adversarial payment review and secure development | Available |
| Day 4 | Architecture, spec-driven workflow, requirement-agent evaluation, end-to-end validation and CI/CD readiness | Guides available |

## Day 1 — Foundations and specification-driven implementation

[Open Day 1 Participant Guide](docs/day-1/README.md)

## Day 2 — Reusable skills and spec-driven workflow

[Open Day 2 Participant Guide](docs/day-2/README.md)

Day 2 uses a separate fictional Private Banking skills workspace. It covers client intelligence, API impact analysis, code review/test design, skill evaluation, ADO work-item retrieval and specification validation.

## Day 3 — Build secure, resilient engineering agents

[Open Day 3 Participant Guide](docs/day-3/README.md)

Day 3 uses a dedicated .NET 10 implementation solution and a synthetic payment-reservation scenario. It covers Microsoft Agent Framework, Azure AI Foundry, six specialised engineering agents, deterministic orchestration, human approval, race-condition/adversarial review, secure development and evaluation.

## Day 4 — Validate and demonstrate the Agentic SDLC workflow

[Open Day 4 Participant Guide](docs/day-4/README.md)

Follow the requested order: architecture walkthrough, spec-driven workflow, requirement-agent evaluations, end-to-end workflow validation, then CI/CD readiness. The Day 4 material contains five participant activity guides and facilitator notes; there is no capstone activity.

## Working conventions

- Follow each day's guides in sequence.
- Keep Day 1, Day 2 and Day 3/Day 4 workspaces separate.
- Use the implementation repository and branch designated for the relevant exercise.
- Review all Copilot-generated changes before applying them.
- Run the specified build and tests; do not rely solely on AI explanations.
- Use synthetic training data only. Never commit credentials, customer data, secrets or production logs.
- Treat all generated output as a proposal until verified.

## Separate implementation repository

[GenAI-and-Agentic-AI-for-SDLC-Investec](https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec)

The repository linked above is the original implementation workspace. The Day 3/Day 4 solution described in the Day 3 guide is a separate Azure Repos project/repository named Investec-Agentic-SDLC. Do not assume these repositories are interchangeable.
