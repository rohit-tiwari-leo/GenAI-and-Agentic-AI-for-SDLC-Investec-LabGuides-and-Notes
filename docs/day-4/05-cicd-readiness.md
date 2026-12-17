# 05 — CI/CD Readiness

## Goal

Explain how the current solution could be checked in CI and what must change before an unattended Foundry evaluation or deployment pipeline is safe.

## Current status

The implementation repository does not currently contain a configured CI/CD pipeline. This activity is a readiness discussion and optional walkthrough of sample validation commands; do not claim a production pipeline or deployment exists.

No hosted application deployment or pull-request creation is part of this local demonstration. <code>ReadyForPullRequest</code> is an application state, not an automated PR action.

## CI stages to explain

A safe first CI workflow can run deterministic checks without calling Foundry:
1. Check out the repository with read-only permissions.
2. Install the supported .NET 10 SDK.
3. Restore packages, build the solution and run unit tests.
4. Install Node.js 22.15 or later in the evaluation directory.
5. Run <code>npm ci</code> and <code>npm run lint:eval</code>.
6. Publish logs and test reports as CI artifacts.

Example commands from the implementation repository:

~~~powershell
dotnet restore Investec.AgenticSdlc.slnx
dotnet build Investec.AgenticSdlc.slnx --no-restore
dotnet test tests/Investec.AgenticSdlc.UnitTests/Investec.AgenticSdlc.UnitTests.csproj --no-restore
Set-Location evaluations/requirement-analysis
npm ci
npm run build
npm run lint:eval
~~~

The live Vally evaluation calls Foundry and can incur usage. Run it only as a deliberate, protected job with an approved identity and environment. The current local <code>DeviceCodeCredential</code> sign-in is interactive and is not suitable for unattended CI. Before automating live evaluations, design and test workload identity/federated credentials, secret-free configuration, cost limits, rate limits and workflow permissions.

## CD controls to discuss

If the team later adds deployment, require:
- Reviewed changes and successful CI checks.
- A separately protected deployment environment.
- Managed/workload identity scoped to the target resource.
- Human approval for production and rollback readiness.
- No ADO PATs, API keys or broad contributor permissions in workflow files.
- Audit records linking source revision, build, approvals and deployed version.

These are design recommendations, not features currently configured in this repository.

## Discussion prompts

- Which checks should run on every pull request, and which Foundry calls should be manual?
- How can model evaluations avoid leaking prompts or work-item content into public logs?
- What identity should the runner use, and what exact resource access does it need?
- How should nondeterministic output, throttling and evaluation costs be handled?
- Which approval is required before deployment, and who owns rollback?

## Checkpoint

Participants can distinguish configured behavior from proposed controls, describe deterministic CI checks, and name the identity and approval changes needed before unattended Foundry calls or deployment.
