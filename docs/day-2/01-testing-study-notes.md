# 01 — Testing and Software Quality: Study Notes

## 1. Why test AI-assisted software?

AI-generated code can compile and still be wrong. Tests provide executable checks of observable behaviour. They do not remove the need for design review, security review or product-owner confirmation, but they make important expectations repeatable.

A useful principle is:

**The specification defines expected behaviour; tests provide executable evidence that the implementation meets it.**

Do not derive expected results solely from the implementation. That can reproduce the same misunderstanding in both code and tests.

## 2. Testing levels used in this lab

| Test type | What it verifies | Example |
|---|---|---|
| Unit test | A focused class or method in isolation | `RefundService.ProcessAsync` calculates a refund correctly |
| Boundary test | Behaviour at and around a limit | Exactly 30 days is eligible; 30 days plus one second is not |
| API contract test | Observable HTTP contract | Invalid quantity returns HTTP 400 and ProblemDetails |
| Integration test | Collaboration among real application components | API request flows through dependency injection to the service |
| Regression test | A previously failing behaviour remains fixed | Exact-30-day test catches the seeded comparison defect |

The Day 2 starter primarily uses xUnit unit tests and ASP.NET Core API contract tests through `WebApplicationFactory`.

## 3. Arrange, Act, Assert (AAA)

A clear unit test commonly has three parts:

1. **Arrange:** create the system under test (SUT), inputs, dependencies and fixed time.
2. **Act:** execute one behaviour.
3. **Assert:** verify the exact observable outcome.

Example:

```csharp
[Fact]
public async Task ProcessAsync_DefectiveItem_ChargesNoFee()
{
    // Arrange
    var (sut, _) = Create(Now.AddDays(-10), 100m, 5);

    // Act
    var result = await sut.ProcessAsync(
        Request(isDefective: true), default);

    // Assert
    Assert.Equal(0m, result.FeeRate);
    Assert.Equal(0m, result.FeeAmount);
    Assert.Equal(100m, result.RefundAmount);
}
```

Assertions should be specific enough to detect the defect. `Assert.NotNull(result)` is not sufficient when the expected refund amount, fee and rate are known.

## 4. Test names and intent

Use names that describe the condition and expected behaviour. The repository uses a pattern similar to:

`MethodName_Condition_ExpectedOutcome`

Examples:
- `ProcessAsync_StandardItemWithinWindow_Applies15PercentFee`
- `ProcessAsync_ReusedIdempotencyKey_ThrowsDuplicate`
- `Refund_InvalidQuantity_Returns400ProblemDetails`

A good test name helps reviewers understand intent without reading every line.

## 5. Deterministic tests

A deterministic test returns the same result when run repeatedly with the same inputs.

Avoid relying on:
- the actual current clock;
- random values without a fixed seed;
- network calls;
- shared mutable state;
- execution order;
- external services.

The refund service accepts `TimeProvider`; tests use `FakeTimeProvider` to control the current time. This makes boundary tests repeatable.

## 6. Boundary-value analysis

Many defects occur at thresholds. Test the boundary and values immediately on either side.

For the 30-day refund rule:

| Elapsed time since delivery | Expected |
|---|---|
| 29 days, 23:59:59 | Eligible |
| Exactly 30 days | Eligible |
| 30 days, 00:00:01 | Rejected |

The exact boundary matters. A comparison of `>` and `>=` produces different behaviour at exactly 30 days.

## 7. Negative and equivalence-class testing

Partition inputs into classes expected to behave similarly, then choose representative cases.

For quantity:
- valid: positive and no greater than purchased quantity;
- invalid: zero;
- invalid: negative;
- invalid: greater than purchased quantity.

For item eligibility:
- eligible physical item;
- digital item;
- final-sale item.

For idempotency:
- new key;
- previously used key.

Do not assume one negative test proves all negative cases.

## 8. API contract assertions

An API contract test should check more than whether a request failed. Check:
- exact HTTP status;
- content type;
- stable ProblemDetails fields where specified;
- absence of stack traces or sensitive data;
- response shape for successful operations.

The repository's API tests use `WebApplicationFactory<Program>` to exercise the ASP.NET Core application in-process.

## 9. Code coverage: what it does and does not mean

- **Line coverage:** proportion of executable lines touched by tests.
- **Branch coverage:** proportion of decision branches exercised.

High coverage does not prove correctness. A line may execute without its result being meaningfully asserted. Coverage is a diagnostic signal that helps locate untested code, not a quality certificate.

The training quality target for the refund service is at least 85% branch coverage. Report the measured result; never claim a target was met without inspecting the generated report. Report line and branch coverage separately.

## 10. Root-cause analysis

Root-cause analysis (RCA) explains why a failure occurred, supported by evidence. It is not a guess and should not stop at the visible symptom.

A disciplined sequence:

1. Reproduce the failure reliably.
2. Record the failing test and expected/actual result.
3. Identify the requirement and acceptance criterion.
4. Inspect the changed code and relevant execution path.
5. Form ranked hypotheses.
6. Identify evidence that supports or falsifies each hypothesis.
7. Confirm the root cause.
8. Fix the cause, add/retain a regression test and run the full suite.

## 11. Regression testing

A regression test captures a previously broken behaviour. It should fail when the defect is present and pass after the fix.

Do not weaken or delete the test to get a green build. If a test fails because its expected behaviour conflicts with the approved specification, resolve the specification with the accountable owner first.

## 12. Copilot's role in testing

Copilot can propose test cases, explain failures and suggest hypotheses. It cannot certify its own code. Ask it to:
- derive tests from specification IDs;
- identify missing equivalence classes and boundaries;
- critique assertions;
- explain a failure using supplied evidence;
- propose the smallest fix;
- show the diff and test evidence.

Keep test execution, assertions, coverage and approval deterministic and independently reviewable.

## Knowledge check

1. Why is exact-boundary testing important?
2. What is the difference between line and branch coverage?
3. Why can high coverage coexist with poor tests?
4. What evidence should support an RCA?
5. Why should a regression test be added before or alongside a defect fix?

Suggested answers: thresholds have inclusive/exclusive semantics; line coverage measures executed lines while branch coverage measures decision outcomes; tests may execute code without asserting meaningful outcomes; RCA needs reproducible failure, requirement, code and test evidence; a regression test proves the defect is detected and guards against recurrence.
