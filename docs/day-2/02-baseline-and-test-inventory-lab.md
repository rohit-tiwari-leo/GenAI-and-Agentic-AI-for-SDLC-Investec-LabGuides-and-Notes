# 02 — Lab: Establish the Baseline and Inventory Existing Tests

## Objective

Establish a known-good baseline before adding tests or introducing the seeded defect. Build a map from specification requirements to implementation and existing test evidence.

## Step 1 — Open the implementation repository

Clone or open the implementation repository:

```bash
git clone https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec.git
cd GenAI-and-Agentic-AI-for-SDLC-Investec
code .
```

If you already cloned it for Day 1, open that local folder instead of cloning a second copy.

## Step 2 — Create a disposable Day 2 branch

Check the working tree:

```bash
git status --short
git branch --show-current
```

Commit or safely set aside any Day 1 work first. Do not proceed with uncommitted changes that could be overwritten by the defect patch.

Create a branch:

```bash
git switch -c day2-testing-rca
```

If the branch already exists, switch to it and confirm it is the intended participant branch. Do not use `main` for the seeded defect exercise.

## Step 3 — Run the baseline

```bash
dotnet --info
dotnet restore OrderRefund.Api.sln
dotnet build OrderRefund.Api.sln --configuration Release --no-restore -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release
```

Record:
- SDK version selected by `global.json`;
- build success or failure;
- total tests passed, failed and skipped;
- any warnings;
- test duration.

If the baseline is not green, diagnose it before continuing. Do not attribute a pre-existing failure to the Day 2 patch.

## Step 4 — Inspect the test project

Open:
- `tests/OrderRefund.Tests/RefundServiceTests.cs`
- `tests/OrderRefund.Tests/ApiContractTests.cs`
- `tests/OrderRefund.Tests/OrderRefund.Tests.csproj`

Identify:
- test framework and runner;
- test project target framework;
- fake time dependency;
- API test host;
- coverage collector package.

The project uses xUnit, ASP.NET Core `WebApplicationFactory`, `FakeTimeProvider` and Coverlet collector.

## Step 5 — Build a test inventory

Open `docs/spec.md` and `docs/TRACEABILITY.md`. Ask Copilot Chat:

```text
Act as a test architect.

Inspect docs/spec.md, docs/TRACEABILITY.md,
tests/OrderRefund.Tests/RefundServiceTests.cs and
tests/OrderRefund.Tests/ApiContractTests.cs.

Do not edit files.

Produce a test inventory with:
- requirement and acceptance-criterion ID;
- expected behaviour;
- existing test name;
- test type (unit, boundary, API contract or integration);
- assertion strength;
- missing positive, negative or boundary cases;
- risk if the behaviour is untested.

Only list tests that exist in the repository. Clearly mark proposed tests as missing.
```

Verify every test name against the source file. Copilot must not invent test evidence.

## Step 6 — Inspect test quality manually

For each test, check:
- Does its name describe the behaviour?
- Are Arrange, Act and Assert clear?
- Is the test deterministic?
- Does it assert exact values/statuses?
- Does it isolate one behaviour?
- Does it verify a meaningful failure condition?

## Expected deliverables

- Recorded green baseline.
- Test inventory mapped to FR/AC identifiers.
- List of test gaps and weak assertions.
- Clean Day 2 working branch.

## Completion checkpoint

Explain why we must record a passing baseline before applying an intentional defect. A test failure is useful evidence only when we know it was caused by the change under investigation.
