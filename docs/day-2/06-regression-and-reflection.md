# 06 — Lab: Fix, Verify Regression and Complete Day 2

## Objective

Correct the seeded defect, prove the regression test now passes, run the full suite, update traceability and prepare a reviewable hand-in.

## Step 1 — Reverse the seeded patch

If you applied only the supplied patch and made no other changes to `RefundService.cs`, reverse it:

```bash
git apply -R patches/day2-boundary-bug.patch
git diff -- src/OrderRefund.Api/Services/RefundService.cs
```

Confirm that the comparison is restored to:

```csharp
if (elapsed > RefundWindow)
    throw new RefundWindowExpiredException(item.OrderId);
```

If you made additional edits, do not reverse the entire file blindly. Restore only the incorrect comparison while preserving reviewed changes.

## Step 2 — Run the focused regression test

```bash
dotnet test tests/OrderRefund.Tests/OrderRefund.Tests.csproj \
  --configuration Release \
  --filter "FullyQualifiedName~EnforcesExactThirtyDayBoundary"
```

Expected: all three theory rows pass:
- 29 days, 23:59:59 — eligible;
- exactly 30 days — eligible;
- 30 days, 00:00:01 — rejected.

The existing boundary theory is the regression test for the seeded defect. Add another test only if your review identified an uncovered case.

## Step 3 — Run the complete verification suite

```bash
dotnet format OrderRefund.Api.sln --verify-no-changes
dotnet build OrderRefund.Api.sln --configuration Release --no-restore -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release --no-build
```

If formatting reports differences, inspect and resolve them intentionally. Record the actual build and test results.

## Step 4 — Re-run coverage

```bash
dotnet test tests/OrderRefund.Tests/OrderRefund.Tests.csproj \
  --configuration Release \
  --collect:"XPlat Code Coverage"
```

Inspect the newly generated report. Report line and branch coverage separately. Do not reuse a pre-fix report as evidence for the final code state.

## Step 5 — Update traceability and RCA

Confirm:
- every listed test method exists;
- FR-1 / AC-3 maps to the boundary theory;
- newly added tests map to the correct FR/AC;
- uncovered requirements are marked as gaps;
- RCA describes the comparison operator defect and the correction;
- coverage figures match the final report.

## Step 6 — Inspect the final diff

```bash
git status --short
git diff --check
git diff
```

Review every changed file. Ensure the intentional defect is not present and no test was weakened.

## Step 7 — Commit the Day 2 work

Stage only the files that belong to the exercise:

```bash
git add tests/ docs/TRACEABILITY.md docs/rca/
git status
git commit -m "test: day2 xunit suite and rca fixes"
```

Do not stage build output, coverage result folders, credentials or unrelated Day 1 changes. If the coverage report is required for submission, place a reviewed summary in the documentation; do not commit transient `TestResults` folders unless instructed.

Push only to your participant branch or fork, not the shared `main` branch:

```bash
git push -u origin day2-testing-rca
```

## Day 2 reflection

1. Which test provided the strongest evidence for the boundary rule?
2. What did coverage reveal that the test inventory did not?
3. Which Copilot hypothesis was incorrect or unsupported?
4. What evidence confirmed the root cause?
5. Why is the regression test more valuable than a one-time manual check?
6. What testing responsibilities should remain deterministic in an AI-assisted SDLC?

## Day 2 exit criteria

- [ ] Baseline was recorded before the defect was applied.
- [ ] Seeded defect reproduced on a disposable branch.
- [ ] Exact-boundary test failed for the expected reason.
- [ ] RCA included specification, test and code evidence.
- [ ] Correct comparison restored.
- [ ] Boundary regression test passed.
- [ ] Full Release build and test suite passed.
- [ ] Final coverage report inspected.
- [ ] Traceability updated and verified.
- [ ] Changes committed to participant branch.

Day 3 moves from a single bounded application workflow into agent design, Microsoft Foundry integration and multi-agent orchestration.
