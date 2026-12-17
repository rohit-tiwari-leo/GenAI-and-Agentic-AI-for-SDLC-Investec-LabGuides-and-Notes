# 06 — Day 1 Validation, Review and Reflection

## 1. Technical verification checklist

Mark each item only after observing the evidence.

- [ ] .NET SDK and .NET 8 / ASP.NET Core runtime verified.
- [ ] NuGet restore completed successfully.
- [ ] Release build completed with warnings treated as errors.
- [ ] Unit and API contract tests passed.
- [ ] Health endpoint returned HTTP 200.
- [ ] Standard eligible item returned the expected 15% fee calculation.
- [ ] Defective item returned zero restocking fee.
- [ ] Digital and final-sale items were rejected according to the specification.
- [ ] Invalid quantity was rejected.
- [ ] Unknown order/item was rejected.
- [ ] Duplicate idempotency behaviour was verified.
- [ ] Specification and implementation plan were reviewed.
- [ ] Generated code diff was inspected.
- [ ] Blazor Overview, Orders and Process a refund pages were explored.
- [ ] You can explain that UI and API use the same C# refund service.

## 2. Requirement-to-test reasoning

Use docs/TRACEABILITY.md in the implementation repository to inspect how specification rules connect to implementation and tests.

| Requirement area | Evidence to locate |
|---|---|
| Exact 30-day boundary | Refund service and exact-boundary test cases |
| Item exclusions | Digital/final-sale logic and corresponding tests |
| Fee calculation | Calculation helper and rounding tests |
| Quantity validation | Service checks and quantity tests |
| Idempotency | Ledger abstraction and duplicate-key test |
| HTTP error contract | Exception handler and API contract tests |

A passing test is meaningful only when its assertion checks the intended behaviour. Review inputs, expected values and failure paths.

## 3. Inspect the application architecture

Be ready to explain:
- The Blazor portal is a presentation layer.
- The API exposes the HTTP contract.
- The C# refund service owns business decisions.
- The in-memory order catalogue and refund ledger are training simplifications.
- The UI dashboard figures are illustrative, not live analytics.
- No real payment is processed.

## 4. Git hygiene and hand-in

Inspect your changes:

~~~powershell
git status
git diff --check
git diff
~~~

Stage only intended Day 1 files. Example:

~~~powershell
git add docs/spec.md docs/plan.md src/ tests/
git status
git commit -m "feat: day1 refund service"
~~~

Use the agreed participant branch or personal fork. Do not push directly to main unless explicitly authorised. Never stage local secrets, tokens, logs containing sensitive data or environment files.

## 5. Reflection questions

1. Which requirement was most ambiguous before clarification?
2. What did Copilot identify that you had not considered?
3. Which Copilot suggestion did you reject or modify, and why?
4. Which correctness properties are enforced by deterministic code rather than a model?
5. What is the difference between a test passing and a feature being production-ready?
6. Which design limitations must be addressed before a real financial workload?
7. What should be reviewed before allowing an agent to modify multiple files?

## 6. Production-readiness discussion

The training starter deliberately does not implement several production concerns. Discuss:
- Durable persistence and transactional idempotency.
- Concurrency and distributed processing.
- Authentication and authorisation.
- Customer identity and privacy.
- Payment-provider integration and reconciliation.
- Audit retention and operational monitoring.
- Deployment, rollback and disaster recovery.

Do not add these to the Day 1 lab unless explicitly included in the approved scope.

## 7. Day 1 exit criteria

You are ready for Day 2 when you can explain the business rules, identify the implementation components, run the tests and demonstrate the API or portal. Day 2 builds on this application and focuses on test quality, boundary conditions, debugging and evidence-driven root-cause analysis.
