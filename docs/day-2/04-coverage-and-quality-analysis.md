# 04 — Lab: Measure Coverage and Evaluate Test Quality

## Objective

Collect code coverage and interpret it correctly. Use the report to identify untested code paths, then assess whether the tests provide meaningful assertions.

## Step 1 — Collect coverage

From the implementation repository root:

```bash
dotnet test tests/OrderRefund.Tests/OrderRefund.Tests.csproj \
  --configuration Release \
  --collect:"XPlat Code Coverage"
```

The Coverlet collector writes a result directory under:

`tests/OrderRefund.Tests/TestResults/<run-id>/coverage.cobertura.xml`

Find the generated file:

PowerShell:

```powershell
Get-ChildItem .\tests\OrderRefund.Tests\TestResults -Recurse -Filter coverage.cobertura.xml
```

Bash:

```bash
find tests/OrderRefund.Tests/TestResults -name coverage.cobertura.xml -print
```

## Step 2 — Inspect the Cobertura report

Open the generated `coverage.cobertura.xml` in VS Code. Inspect the package/class for `RefundService`.

Record:
- line-rate / line coverage;
- branch-rate / branch coverage;
- lines covered and valid;
- branches covered and valid;
- methods with no coverage.

Do not confuse the XML `line-rate` with `branch-rate`. Report both.

## Step 3 — Optional: generate a readable HTML report

If the facilitator permits installing the ReportGenerator .NET global tool:

```bash
dotnet tool install --global dotnet-reportgenerator-globaltool
```

If it is already installed, update only if required by the environment. Generate a report using the actual path returned by the search command:

```bash
reportgenerator \
  -reports:"tests/OrderRefund.Tests/TestResults/**/coverage.cobertura.xml" \
  -targetdir:"artifacts/coverage" \
  -reporttypes:Html
```

Open `artifacts/coverage/index.html` in a browser. If installing a global tool is not permitted, inspect Cobertura XML directly.

## Step 4 — Interpret the result

The training quality target for the refund service is at least 85% branch coverage. This is a target, not a pre-declared result.

Ask:
- Which branches are not executed?
- Are untested branches business-critical?
- Are error paths represented?
- Are tests asserting exact results?
- Are there tests that execute lines but would still pass for an incorrect result?

Do not add meaningless tests merely to increase a percentage.

## Step 5 — Ask Copilot to analyse coverage gaps

Provide the coverage report and relevant source/test files:

```text
Act as a test quality reviewer.

Analyse the supplied Cobertura coverage report together with
RefundService.cs and the existing tests.

Return:
1. Measured line coverage and branch coverage separately.
2. Uncovered lines and branches relevant to refund behaviour.
3. Missing tests mapped to FR/AC identifiers.
4. Risk-based priority for each gap.
5. Proposed test names and exact expected assertions.

Do not invent coverage numbers or claim that unexecuted code is covered.
Do not modify files.
```

Validate every reported gap against the XML and source.

## Step 6 — Prepare a concise coverage summary

Record:

| Measure | Actual result | Target / interpretation |
|---|---:|---|
| RefundService line coverage | Fill from report | Report measured value |
| RefundService branch coverage | Fill from report | Target at least 85% |
| Critical uncovered paths | List | No unexplained critical gaps |
| Weak assertions found | List | Strengthen where justified |

## Important interpretation

Coverage answers: "Was this code executed by the tests?" It does not answer: "Was the behaviour correct?" A high branch-coverage number does not replace requirement traceability, assertion review, integration testing or security review.

## Expected deliverables

- Cobertura coverage file.
- Optional HTML coverage report.
- Measured line and branch coverage values.
- Prioritised list of meaningful test gaps.
- Short explanation of coverage limitations.
