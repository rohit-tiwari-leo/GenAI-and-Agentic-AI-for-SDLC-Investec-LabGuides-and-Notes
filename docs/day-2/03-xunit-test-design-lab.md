# 03 — Lab: Design, Generate and Audit xUnit Tests

## Objective

Use GitHub Copilot to propose additional tests from the specification, then review and execute those tests. The aim is meaningful behavioural coverage, not a large number of generated test methods.

## Step 1 — Start from the test inventory

Use the gaps identified in [02 — Baseline and test inventory](02-baseline-and-test-inventory-lab.md).

Prioritise:
- exact 30-day boundary and one second beyond;
- digital and final-sale exclusions;
- zero, negative and above-purchased quantity;
- defective and non-defective fee calculation;
- decimal midpoint rounding;
- duplicate idempotency key;
- unknown order/item;
- API status and ProblemDetails contract.

## Step 2 — Ask Copilot to propose tests, not immediately edit

In Copilot Chat, include `docs/spec.md`, `docs/TRACEABILITY.md` and the existing test files.

Paste:

```text
Act as a senior .NET test engineer.

Derive additional xUnit tests from docs/spec.md and docs/TRACEABILITY.md.
Inspect the existing tests first so you do not duplicate them.

For each proposed test, provide:
1. Test name.
2. FR/AC identifier.
3. Arrange inputs and dependency setup.
4. Act operation.
5. Exact expected assertion.
6. Why this case matters.
7. Whether it is unit, boundary or API contract testing.

Cover positive, negative, equivalence-class and boundary cases.
Use FakeTimeProvider for time-dependent tests.
Use decimal values for currency.
Do not change production code.
Do not weaken existing assertions.
Show the proposed test cases before editing any file.
```

Review the proposed list. Ask the facilitator about any ambiguity in business expectations.

## Step 3 — Implement the approved tests

After reviewing the proposals, use Copilot Agent Mode:

```text
Implement only the approved missing tests in
tests/OrderRefund.Tests/RefundServiceTests.cs and
tests/OrderRefund.Tests/ApiContractTests.cs.

Constraints:
- Follow the existing xUnit conventions and Arrange/Act/Assert structure.
- Reuse the existing test helpers where appropriate.
- Use FakeTimeProvider for time-boundary tests.
- Assert exact monetary values, exception types, HTTP status codes
  and response content types as required.
- Use unique idempotency keys for independent API requests.
- Do not modify production source code, project files or specifications.
- Do not delete or weaken an existing test.
- Do not commit or push.

After editing, list each test added and its FR/AC mapping.
```

## Step 4 — Review the generated test diff

Inspect every changed test. Reject:
- tests that merely assert a result is not null;
- tests that repeat the same input and assertion without new coverage;
- tests that derive expected values from the implementation under test;
- tests dependent on the real system clock;
- tests that rely on execution order or shared state;
- tests that catch every exception and pass regardless of the failure;
- tests that silently change the specification.

## Step 5 — Run the focused test project

```bash
dotnet test tests/OrderRefund.Tests/OrderRefund.Tests.csproj --configuration Release
```

If a test fails, inspect the failure and determine whether the issue is in the test, implementation or approved requirement. Do not change the assertion simply to obtain a green result.

## Step 6 — Run the complete solution suite

```bash
dotnet test OrderRefund.Api.sln --configuration Release
```

## Step 7 — Update traceability

Ask Copilot:

```text
Update docs/TRACEABILITY.md to include only tests that now exist.
For each FR/AC, list the exact test method name and test file.
Identify requirements that still have no test evidence.
Do not claim coverage percentages.
Show the diff for review.
```

Verify all referenced test methods exist.

## Expected deliverables

- Additional meaningful xUnit and/or API contract tests.
- Reviewed assertions.
- Updated `docs/TRACEABILITY.md`.
- Passing focused and full test runs.

## Completion checkpoint

Choose one new test and explain how its assertion would fail if the implementation violated the requirement.
