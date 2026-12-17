# Day 1 — Specify, Plan and Build with GitHub Copilot

Welcome to Day 1 of **GenAI & Agentic AI for SDLC**. This is a participant workbook: follow the learning path, run the commands, use the prompts, inspect generated changes and record evidence at each checkpoint.

**Scenario:** OrderRefund — a synthetic order-return and refund application.  
**Stack:** C# 12, .NET 8, ASP.NET Core, Blazor Interactive Server, VS Code, GitHub Copilot, Git and GitHub.  
**Duration:** Six hours of learning and hands-on work.

## Learning outcomes

By the end of Day 1, you should be able to:
- Distinguish generative AI assistants, coding agents and deterministic workflows.
- Explain bounded autonomy, tool permissions and human approval.
- Interrogate business requirements without allowing AI to invent policy.
- Produce a testable specification with stable requirement and acceptance-criterion IDs.
- Use Copilot Plan Mode to create a repository-grounded implementation plan.
- Use Copilot Agent Mode to implement or refine C#/.NET code.
- Review diffs, build output, tests and API behaviour as independent evidence.
- Explain how requirements, specifications, plans, code and tests remain traceable.

## Day 1 learning path

| Step | Topic | Participant guide |
|---|---|---|
| 1 | Agentic AI and modern SDLC | [01 — Concepts and study notes](01-concepts-and-study-notes.md) |
| 2 | Environment and application setup | [02 — Environment setup](02-environment-setup.md) |
| 3 | Requirement interrogation and specification | [03 — Requirements-to-specification lab](03-requirements-to-specification-lab.md) |
| 4 | Repository exploration and planning | [04 — Implementation planning lab](04-implementation-planning-lab.md) |
| 5 | C#/.NET implementation and portal walkthrough | [05 — .NET implementation lab](05-dotnet-implementation-lab.md) |
| 6 | Validation, hand-in and reflection | [06 — Validation and reflection](06-validation-and-reflection.md) |

## Implementation repository

Work in the separate application repository:

[GenAI-and-Agentic-AI-for-SDLC-Investec](https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec)

Important paths:
- docs/requirements.md — business requirement and design questions.
- docs/spec.md — technical specification and acceptance criteria.
- docs/plan.md — implementation plan.
- .github/copilot-instructions.md — repository-level Copilot guidance.
- .github/prompts/grill-me.prompt.md — reusable requirement-interrogation prompt.
- src/OrderRefund.Api/ — ASP.NET Core API, Blazor portal, domain contracts and services.
- tests/OrderRefund.Tests/ — xUnit tests.
- samples/OrderRefund.http — HTTP requests for API verification.
- docs/TRACEABILITY.md — links between requirements, implementation and tests.

## Application behaviour and training boundaries

The application contains:
- **Overview:** dashboard, illustrative KPI cards, sample orders and refund-policy summary.
- **Orders:** seeded order catalogue and search.
- **Process a refund:** select an order, enter quantity, choose defective/non-defective and inspect the result.

The Blazor UI calls the same C# refund service used by the API. The UI does not own the business rules. Dashboard metrics are illustrative, the order catalogue and refund ledger use in-memory training data, the ledger resets when the application restarts, and no real payment is issued.

## Important working agreement

- Copilot output is a proposal, not an authority on business rules.
- Review the full diff before accepting generated changes.
- Do not change business policy to make generated code or tests pass.
- Use synthetic training data only.
- Never paste customer data, production secrets, tokens or credentials into prompts.
- Do not commit secrets or local credential files.
- The starter repository may already implement some behaviours. Inspect the baseline before regenerating code.
- Treat actual source and executed test results as the source of truth when a slide, sample or generated response differs.

## Completion criteria

Day 1 is complete when you can show:
- A reviewed specification with testable acceptance criteria.
- A reviewed implementation plan consistent with the actual repository.
- A reviewed C# implementation/diff.
- A successful Release build and test run.
- A running application and health endpoint.
- Standard and defective refund outcomes demonstrated through API or portal.
- Negative scenarios verified using supplied HTTP requests/tests.
- A commit containing only reviewed Day 1 work.

Start with [01 — Concepts and study notes](01-concepts-and-study-notes.md).
