# Day 1 Participant Guide — Specify and Build with GitHub Copilot

Welcome to Day 1 of **GenAI & Agentic AI for SDLC**. This guide combines study notes, practical exercises and step-by-step instructions for the OrderRefund training application.

## Learning outcomes

By the end of Day 1, you should be able to:

- Explain how generative AI assistants, coding agents and bounded autonomy differ.
- Convert a business requirement into a testable technical specification.
- Use GitHub Copilot Chat to interrogate requirements, explore a repository and create an implementation plan.
- Review AI-generated changes rather than accepting them blindly.
- Build and run a C# / .NET 8 Web API.
- Explain how requirements, specification, plan, code and acceptance tests remain traceable.

## Day 1 learning path

| Sequence | Topic | Participant guide |
|---|---|---|
| 1 | Agentic AI and modern SDLC | [01 — Concepts and study notes](01-concepts-and-study-notes.md) |
| 2 | Environment setup | [02 — Environment setup](02-environment-setup.md) |
| 3 | Spec-Driven Development | [03 — Requirements to specification lab](03-requirements-to-specification-lab.md) |
| 4 | Planning with Copilot | [04 — Implementation planning lab](04-implementation-planning-lab.md) |
| 5 | Build the OrderRefund API | [05 — C#/.NET implementation lab](05-dotnet-implementation-lab.md) |
| 6 | Verify and reflect | [06 — Validation and reflection](06-validation-and-reflection.md) |

## Implementation repository

Clone and work in the separate application repository:

https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec

Important paths in that repository:

- `docs/requirements.md` — business requirements and deliberate design questions.
- `docs/spec.md` — technical specification and acceptance criteria.
- `docs/plan.md` — implementation plan.
- `src/OrderRefund.Api/` — ASP.NET Core application, domain contracts and services.
- `tests/OrderRefund.Tests/` — xUnit tests.
- `samples/OrderRefund.http` — HTTP requests for API verification.
- `docs/TRACEABILITY.md` — relationship between specification, implementation and tests.

## Important working agreement

GitHub Copilot is an assistant, not the authority for business rules. You remain responsible for requirements, design decisions, code review, tests and approval. Never paste real customer data, production secrets, access tokens or confidential business information into prompts.

The starter contains an implemented baseline so that the class can inspect and reason about working code. During the lab, treat the specification as the source of truth and review proposed changes before applying them.

## Completion criteria

Day 1 is complete when you can show:

- A reviewed specification with testable acceptance criteria.
- An implementation plan consistent with the existing architecture.
- A successful Release build.
- A successful test run.
- A running API and at least the standard and defective refund requests verified.
- A commit containing your reviewed Day 1 work.

Continue to [01 — Concepts and study notes](01-concepts-and-study-notes.md).
