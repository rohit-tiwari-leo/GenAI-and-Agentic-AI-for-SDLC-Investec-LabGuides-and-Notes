# 05 — Lab: Reproduce the Seeded Defect and Perform Root-Cause Analysis

## Objective

Reproduce a deliberate off-by-one boundary defect, collect evidence, use Copilot to develop and test hypotheses, and identify the actual root cause before changing code.

## Safety and preconditions

- Work only on your disposable `day2-testing-rca` branch.
- Confirm the working tree is clean before applying the patch.
- Do not apply the patch on `main` or a shared branch.
- Confirm the baseline suite passed before the patch.
- The patch intentionally changes one comparison in `RefundService.cs`.

Check:

```bash
git status --short
git branch --show-current
```

If `git status --short` shows changes, commit or safely set them aside before proceeding.

## Step 1 — Understand the intended rule

Read FR-1 / AC-3 in `docs/spec.md` and the corresponding row in `docs/TRACEABILITY.md`.

The approved behaviour is:
- exactly 30 x 24 hours since delivery is eligible;
- more than 30 days is expired.

The implementation should reject only when elapsed time is greater than the refund window.

## Step 2 — Apply the seeded defect

```bash
git apply patches/day2-boundary-bug.patch
git diff -- src/OrderRefund.Api/Services/RefundService.cs
```

Expected diff:

```diff
- if (elapsed > RefundWindow)
+ if (elapsed >= RefundWindow)
```

The patch changes the inclusive boundary into an exclusive boundary. Do not make any other change.

If Git reports that the patch does not apply, stop and inspect the current source and branch. Do not force-apply it.

## Step 3 — Run only the boundary test

```bash
dotnet test tests/OrderRefund.Tests/OrderRefund.Tests.csproj \
  --configuration Release \
  --filter "FullyQualifiedName~EnforcesExactThirtyDayBoundary"
```

Expected: the theory case for exactly 30 days fails because the implementation rejects it. The 29 days, 23:59:59 case should remain eligible, and 30 days plus one second should remain rejected.

Capture:
- failing test name and input row;
- expected versus actual behaviour;
- full failure message;
- `git diff`;
- the comparison in `RefundService.cs`;
- FR-1 / AC-3 from `docs/spec.md`.

## Step 4 — Ask Copilot for evidence-based hypotheses

Attach or reference:
- `docs/spec.md`;
- `tests/OrderRefund.Tests/RefundServiceTests.cs`;
- `src/OrderRefund.Api/Services/RefundService.cs`;
- the failing test output;
- the output of `git diff`.

Prompt:

```text
Act as an experienced .NET production incident investigator.

We have a reproducible failure in
ProcessAsync_EnforcesExactThirtyDayBoundary.

Expected behaviour: exactly 30 x 24 hours is eligible.
Observed behaviour: the exact boundary is rejected.

Use only the supplied specification, test output and source diff.

1. State the observed facts separately from assumptions.
2. Give three ranked root-cause hypotheses.
3. For each hypothesis, cite the exact code/test/spec evidence.
4. State what evidence would confirm or falsify it.
5. Identify the smallest safe correction.
6. Identify any regression test required.

Do not edit files. Do not change the expected business rule.
Do not claim a hypothesis is confirmed without evidence.
```

Review the hypotheses. The confirmed defect should be the comparison operator changed from `>` to `>=`. The test and specification together establish why the exact boundary must remain eligible.

## Step 5 — Write the RCA note

Create a short note in your own working branch, for example `docs/rca/day2-boundary-defect.md`, containing:

- Incident summary.
- Expected and observed behaviour.
- Impacted requirement and acceptance criterion.
- Reproduction command and failing test.
- Root cause with code evidence.
- Corrective action.
- Regression test.
- Verification evidence.

Do not include credentials, personal data or real production incident information.

## Expected deliverables

- Reproducible failing boundary test.
- Captured diff and test output.
- Evidence-based RCA note.
- Confirmed root cause, not just a list of guesses.

## Completion checkpoint

Explain why the defect is an off-by-one boundary error and why changing the test to expect rejection would encode the defect rather than fix it.
