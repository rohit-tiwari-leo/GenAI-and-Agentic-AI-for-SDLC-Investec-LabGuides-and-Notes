# Day 2 Participant Guide — Test, Diagnose and Improve with GitHub Copilot

Day 2 builds on the OrderRefund API from Day 1. The focus is not simply generating more tests: it is proving that the tests express the specification, diagnosing a deliberately introduced defect from evidence, and preventing regression.

## Learning outcomes

By the end of Day 2, you should be able to:

- Explain the role of unit tests, API contract tests, boundary tests and regression tests.
- Use xUnit and `WebApplicationFactory` to verify behaviour.
- Use GitHub Copilot to propose tests and review their quality.
- Identify weak assertions, missing cases and misleading coverage.
- Reproduce the seeded 30-day refund-window defect.
- Perform evidence-driven root-cause analysis (RCA).
- Correct the defect and demonstrate that a regression test prevents its return.
- Produce test and coverage evidence that can be reviewed by another engineer.

## Day 2 learning path

| Sequence | Topic | Participant guide |
|---|---|---|
| 1 | Testing concepts and quality principles | [01 — Testing study notes](01-testing-study-notes.md) |
| 2 | Test suite and baseline | [02 — Baseline and test inventory](02-baseline-and-test-inventory-lab.md) |
| 3 | Test generation and audit | [03 — xUnit test design lab](03-xunit-test-design-lab.md) |
| 4 | Coverage and evidence | [04 — Coverage and quality analysis](04-coverage-and-quality-analysis.md) |
| 5 | Seeded defect and RCA | [05 — Debugging and root-cause analysis](05-debugging-and-rca-lab.md) |
| 6 | Fix, regression and hand-in | [06 — Regression verification and reflection](06-regression-and-reflection.md) |

## Implementation repository

Use the separate application repository for all code and test changes:

https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec

Relevant files:

- `docs/spec.md` — approved business and technical specification.
- `docs/TRACEABILITY.md` — specification-to-implementation-to-test mapping.
- `docs/labs/day2-testing-and-rca.md` — instructor's original Day 2 exercise.
- `src/OrderRefund.Api/Services/RefundService.cs` — refund eligibility and calculation logic.
- `tests/OrderRefund.Tests/RefundServiceTests.cs` — service-level tests.
- `tests/OrderRefund.Tests/ApiContractTests.cs` — API contract tests.
- `patches/day2-boundary-bug.patch` — intentional training defect.
- `samples/incidents/day2-boundary-failure.md` — incident symptom and evidence checklist.

## Important lab safety

The seeded patch intentionally makes the exact 30-day boundary incorrect. Apply it only on a disposable Day 2 branch with a clean working tree. Do not apply it to `main` or a shared instructor branch. Never change the test expectation simply to make the test pass.

Use synthetic training data only. Do not commit credentials, customer data, secrets or production logs.

## Completion criteria

Day 2 is complete when you can demonstrate:

- A passing baseline test suite.
- A test inventory mapped to specification requirements.
- Additional meaningful tests with precise assertions.
- A coverage report, with line and branch coverage reported separately.
- Reproduction of the seeded boundary defect.
- An evidence-based root-cause analysis.
- A corrected implementation and passing regression test.
- Updated traceability and a reviewable commit.

Start with [01 — Testing study notes](01-testing-study-notes.md).
