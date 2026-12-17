# 02 — Environment and local agent run

## 1. Clone and open the implementation repository
Use the implementation repository, not the participant-guides repository.

```bash
git clone https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec.git
cd GenAI-and-Agentic-AI-for-SDLC-Investec
code .
```

If you already cloned it for Day 1, open that existing checkout and confirm the working tree before proceeding:

```bash
git status --short
dotnet --info
```

The solution targets .NET 8. Confirm an 8.x SDK is available.

## 2. Restore and verify the baseline
```bash
dotnet restore OrderRefund.Api.sln
dotnet build OrderRefund.Api.sln --configuration Release --no-restore -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release --no-build
```

Do not continue until the baseline build and tests have completed. Record the actual pass/fail summary; do not assume the expected result.

## 3. Inspect the agent project
Open these files:
- `src/OrderRefund.Agent/OrderRefund.Agent.csproj`
- `src/OrderRefund.Agent/Program.cs`
- `src/OrderRefund.Agent/ReadOnlyRepositoryTools.cs`
- `docs/ARCHITECTURE.md`
- `schemas/handoff.schema.json`

The agent project is a .NET 8 console application. The current `Program.cs` reads `docs/spec.md` and `src/OrderRefund.Api/Services/RefundService.cs`, invokes the test tool, and writes `artifacts/diagnostic-report.json`.

## 4. Run the local agent
From the repository root:

```bash
dotnet run --project src/OrderRefund.Agent
```

Observe the console output:
- Repository root discovery.
- Explicit read-only tool policy.
- File-read tool calls.
- Test tool exit code and output.
- Diagnostic report path.
- Human approval reminder.

Inspect `artifacts/diagnostic-report.json`. Confirm that the report contains an issue identifier, files read, ranked hypothesis, recommendation, approval-required indicator and stop reason. The exact values depend on the run; report what you actually observe.

## 5. Review the boundary
The local demo intentionally does not autonomously edit code, push branches, create PRs or deploy. The diagnostic report is an artifact for a human to review, not authorization to act.

## Checkpoint
Capture the baseline build/test result and local agent output. Explain why a successful agent run is not equivalent to a successful diagnosis or an approved code change.
