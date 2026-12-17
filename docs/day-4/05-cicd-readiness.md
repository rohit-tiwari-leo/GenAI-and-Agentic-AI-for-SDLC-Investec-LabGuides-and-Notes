# 05 — CI/CD Readiness

## Purpose

Participants should be ready to explain how this application can be checked automatically and what identity, security and operational controls are needed before automating Foundry calls or deployment.

This is a readiness lesson. The current implementation repository has no configured CI/CD pipeline. The examples below are proposed teaching material, not an existing pipeline. Do not present them as a successful deployment or an already-running build.

## Learning objectives

You will be able to:

- Explain continuous integration (CI) as repeatable validation of a source change.
- Explain continuous delivery/deployment (CD) as a separately controlled release of an artifact to an environment.
- Identify checks that can run without model credentials.
- Explain why interactive device-code sign-in is unsuitable for an unattended build.
- Describe how identity, branch policy, human approval, logs and rollback protect the release process.

## Vocabulary

- **Build:** compile the source and produce outputs. A successful build does not prove requirements are satisfied.
- **Test:** execute checks against defined inputs. A test result is meaningful only for the code and configuration it actually exercised.
- **Pipeline:** a versioned set of steps executed by an agent in response to a trigger or manual request.
- **Artifact:** a versioned output from a build, such as a package or container image.
- **Environment:** an isolated runtime target such as development, test or production.
- **Service connection/workload identity:** a controlled identity a pipeline uses to access an Azure resource. It is not a developer's interactive login.
- **Branch policy:** repository rules that require build validation, reviewer approval or other checks before a PR can be completed.

## Current readiness facts

In this workshop implementation:

- The application is run locally from VS Code.
- Local build and unit-test commands are configured in the workflow.
- The standalone Vally project has a pinned npm lockfile and a lint step.
- The live Vally suite calls Azure AI Foundry and has usage/cost implications.
- The application uses an interactive device-code credential for local development; that credential flow is not suitable for unattended CI.
- No CI pipeline, hosted app deployment, automatic PR creation or CD environment is configured.

Explain these facts before showing any YAML. A sample pipeline does not change the repository’s current status.

## A safe first CI design

The first pipeline should run checks that do not require live model access:

1. Trigger validation when changes are pushed to the integration branch.
2. Use a clean, disposable build agent.
3. Check out source with read-only permissions.
4. Install the required .NET SDK.
5. Restore and build the solution.
6. Run the deterministic unit-test project.
7. Install the Node version required by Vally.
8. Run npm clean install, TypeScript build and Vally specification lint.
9. Publish test/build logs as artifacts for review.
10. Fail the job if any required command fails.

A representative Azure Pipelines skeleton follows. It is an example for discussion; validate it against the team's agent pool, branch names and repository policy before adding it to a real repository.

~~~yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: windows-latest

steps:
  - task: UseDotNet@2
    displayName: Install .NET 10 SDK
    inputs:
      packageType: sdk
      version: 10.x

  - script: dotnet restore Investec.AgenticSdlc.slnx
    displayName: Restore solution

  - script: dotnet build Investec.AgenticSdlc.slnx --no-restore
    displayName: Build solution

  - script: dotnet test tests/Investec.AgenticSdlc.UnitTests/Investec.AgenticSdlc.UnitTests.csproj --no-restore
    displayName: Run unit tests

  - task: NodeTool@0
    displayName: Install Node.js 22
    inputs:
      versionSpec: 22.x

  - script: npm ci
    displayName: Install evaluation dependencies
    workingDirectory: $(Build.SourcesDirectory)/evaluations/requirement-analysis

  - script: npm run build
    displayName: Build Vally executor
    workingDirectory: $(Build.SourcesDirectory)/evaluations/requirement-analysis

  - script: npm run lint:eval
    displayName: Validate Vally evaluation spec
    workingDirectory: $(Build.SourcesDirectory)/evaluations/requirement-analysis
~~~

For Azure Repos, configure PR build validation and reviewer requirements through branch policies for the target branch. Do not assume that copying a GitHub Actions PR-trigger example configures Azure Repos branch policy.

## Should CI call the live model?

Not by default. A live model evaluation is slower, can incur cost, can be throttled, and may vary between runs. Keep fast deterministic checks in required PR validation. If the team later wants a live evaluation job:

- Make it deliberate or manual at first.
- Use a dedicated least-privilege workload identity, not a developer device code or personal account.
- Scope access to only the required Foundry project/deployment.
- Do not expose credentials or model access to untrusted fork/PR code.
- Set cost, concurrency, retry and timeout limits.
- Redact prompts, work-item content and sensitive output from public logs.
- Record deployment name, scenario version, run timestamp and grader outcomes.
- Decide which failures block a merge and which require human review.
- Verify the process can report model token usage, since the current custom Vally executor does not send provider token counts.

Before adding such a job, the application credential configuration itself must support a non-interactive identity flow. A pipeline secret alone is not a safe substitute for a deliberate identity design.

## CD: what would need to exist

Deployment is separate from CI. Before a CD workflow is built, the team needs to choose:

- Target hosting platform and network boundary.
- Artifact format and versioning.
- Configuration and secret-management strategy.
- Runtime identity and resource permissions.
- Environment promotion path, such as development → test → production.
- Human approval rules for production.
- Health checks, monitoring and rollback strategy.
- Audit trail connecting source revision, artifact, approval and deployed version.

None of these deployment steps is configured by this local demo. The Day 4 CI/CD segment is ready to explain if asked; it does not deploy the application.

## Discussion exercise

For each proposed pipeline step, decide whether it is deterministic, model-dependent or a release action:

| Step | Category | Should it run on every PR? | Needs cloud identity? |
|---|---|---|---|
| .NET build | Deterministic validation | Usually yes | No |
| Unit tests | Deterministic validation | Usually yes | Usually no |
| Vally spec lint | Deterministic validation | Usually yes | No |
| Live Foundry evaluation | Model-dependent evaluation | Usually manual/protected initially | Yes |
| Deploy to test environment | Release action | Depends on policy | Yes |
| Deploy to production | Protected release action | Only after approval | Yes |

Ask participants to defend each answer. The best policy depends on latency, cost, data sensitivity and what a failed check means.

## Checkpoint

Participants can explain the difference between existing local checks and a proposed pipeline, identify why interactive sign-in cannot be reused by an unattended agent, and name controls required before live model evaluation or deployment.
