# 01 — Environment, Azure AI Foundry and Your First C# Agent

## Goal

Create a dedicated .NET 10 solution, connect it to a model deployment in Azure AI Foundry using Azure identity, and invoke your first Microsoft Agent Framework agent.

## 1. Create the workspace

Open PowerShell:

~~~powershell
New-Item -ItemType Directory -Force -Path C:\Investec | Out-Null
Set-Location C:\Investec
New-Item -ItemType Directory -Force -Path .\Investec-Agentic-SDLC | Out-Null
Set-Location .\Investec-Agentic-SDLC
~~~

Open this folder in VS Code (**File → Open Folder**). Do not overwrite Day 1 or Day 2 workspaces.

## 2. Verify prerequisites

~~~powershell
dotnet --list-sdks
dotnet --version
git --version
az version
~~~

Use .NET 10 SDK or later for the documented current Foundry hosted-agent path. If unavailable, use the approved prepared environment; do not silently retarget to .NET 8 and assume hosted deployment compatibility.

Sign in to Azure:

~~~powershell
az login --use-device-code
az account show
az account list --output table
~~~

If necessary, select the approved training subscription:

~~~powershell
az account set --subscription "<SUBSCRIPTION-ID-OR-NAME>"
az account show --output table
~~~

Verify the active identity before Azure operations. Azure Portal/Foundry and Azure DevOps may use separate identities. Do not assume one sign-in grants access to both.

## 3. Create or verify Azure AI Foundry deployment

Use the approved Azure tenant/subscription.

Target naming (confirm availability in your subscription):
- Resource group: **rg-investec-agentic-sdlc-day3**
- Foundry resource: **aif-investec-agentic-sdlc**
- Foundry project: **prj-investec-agentic-sdlc-day3**
- Preferred deployment name: **gpt-4o-mini-investec-day3**
- Preferred region: **centralindia** only if Foundry and the selected model are available there.

In Azure AI Foundry:
1. Open or create the resource group and Foundry resource.
2. Create/open project **prj-investec-agentic-sdlc-day3**.
3. Deploy an available approved chat model.
4. Wait until deployment status is ready.
5. Copy the exact **Project endpoint**.
6. Record actual resource, region, model family/version, deployment name and endpoint location in docs/architecture/day3-agent-architecture.md. Do not record credentials.

If GPT-4o mini is unavailable, choose an approved available chat model and use a deployment name that accurately reflects it. Do not label a different model as GPT-4o mini.

## 4. Configure local environment

~~~powershell
$env:FOUNDRY_PROJECT_ENDPOINT="<ACTUAL-FOUNDRY-PROJECT-ENDPOINT>"
$env:AZURE_AI_MODEL_DEPLOYMENT_NAME="gpt-4o-mini-investec-day3"
if ($env:FOUNDRY_PROJECT_ENDPOINT) { "Foundry endpoint configured" }
if ($env:AZURE_AI_MODEL_DEPLOYMENT_NAME) { "Model deployment configured" }
~~~

Replace the endpoint placeholder with the exact project endpoint. Do not paste API keys into source code, prompts or Git. Use Azure identity for local authentication. Never commit .env, credentials, PATs or access tokens.

## 5. Create the solution

Run from the repository root:

~~~powershell
dotnet new sln -n Investec.AgenticSdlc
dotnet new webapi -n Investec.AgenticSdlc.Api -o src/Investec.AgenticSdlc.Api --framework net10.0
dotnet new classlib -n Investec.AgenticSdlc.Agents -o src/Investec.AgenticSdlc.Agents --framework net10.0
dotnet new classlib -n Investec.AgenticSdlc.Application -o src/Investec.AgenticSdlc.Application --framework net10.0
dotnet new classlib -n Investec.AgenticSdlc.Domain -o src/Investec.AgenticSdlc.Domain --framework net10.0
dotnet new classlib -n Investec.AgenticSdlc.Infrastructure -o src/Investec.AgenticSdlc.Infrastructure --framework net10.0
dotnet new xunit -n Investec.AgenticSdlc.UnitTests -o tests/Investec.AgenticSdlc.UnitTests --framework net10.0
~~~

Add projects:

~~~powershell
dotnet sln add src/Investec.AgenticSdlc.Api/Investec.AgenticSdlc.Api.csproj
dotnet sln add src/Investec.AgenticSdlc.Agents/Investec.AgenticSdlc.Agents.csproj
dotnet sln add src/Investec.AgenticSdlc.Application/Investec.AgenticSdlc.Application.csproj
dotnet sln add src/Investec.AgenticSdlc.Domain/Investec.AgenticSdlc.Domain.csproj
dotnet sln add src/Investec.AgenticSdlc.Infrastructure/Investec.AgenticSdlc.Infrastructure.csproj
dotnet sln add tests/Investec.AgenticSdlc.UnitTests/Investec.AgenticSdlc.UnitTests.csproj
~~~

Add project references:

~~~powershell
dotnet add src/Investec.AgenticSdlc.Api/Investec.AgenticSdlc.Api.csproj reference src/Investec.AgenticSdlc.Application/Investec.AgenticSdlc.Application.csproj
dotnet add src/Investec.AgenticSdlc.Api/Investec.AgenticSdlc.Api.csproj reference src/Investec.AgenticSdlc.Agents/Investec.AgenticSdlc.Agents.csproj
dotnet add src/Investec.AgenticSdlc.Application/Investec.AgenticSdlc.Application.csproj reference src/Investec.AgenticSdlc.Domain/Investec.AgenticSdlc.Domain.csproj
dotnet add src/Investec.AgenticSdlc.Infrastructure/Investec.AgenticSdlc.Infrastructure.csproj reference src/Investec.AgenticSdlc.Application/Investec.AgenticSdlc.Application.csproj
dotnet add src/Investec.AgenticSdlc.Infrastructure/Investec.AgenticSdlc.Infrastructure.csproj reference src/Investec.AgenticSdlc.Domain/Investec.AgenticSdlc.Domain.csproj
dotnet add tests/Investec.AgenticSdlc.UnitTests/Investec.AgenticSdlc.UnitTests.csproj reference src/Investec.AgenticSdlc.Domain/Investec.AgenticSdlc.Domain.csproj
dotnet add tests/Investec.AgenticSdlc.UnitTests/Investec.AgenticSdlc.UnitTests.csproj reference src/Investec.AgenticSdlc.Application/Investec.AgenticSdlc.Application.csproj
~~~

## 6. Add Agent Framework packages

Verify current Microsoft documentation and installed versions because APIs evolve and some integrations may be prerelease:

~~~powershell
dotnet add src/Investec.AgenticSdlc.Agents/Investec.AgenticSdlc.Agents.csproj package Microsoft.Agents.AI.Foundry --prerelease
dotnet add src/Investec.AgenticSdlc.Agents/Investec.AgenticSdlc.Agents.csproj package Azure.AI.Projects --prerelease
dotnet add src/Investec.AgenticSdlc.Agents/Investec.AgenticSdlc.Agents.csproj package Azure.Identity
dotnet restore
dotnet build
~~~

If restore fails, inspect NuGet sources, package IDs and prerelease policy. Do not combine examples from incompatible package versions.

## 7. Create the Foundry agent factory and first invocation

In VS Code Agent Mode, ask Copilot:

~~~text
Inspect the current official Microsoft Agent Framework C# quickstart and the installed package versions in this repository.

Create a minimal Foundry-backed agent in src/Investec.AgenticSdlc.Agents.

Requirements:
- Use C# only.
- Use Microsoft Agent Framework with the Azure AI Foundry provider.
- Read FOUNDRY_PROJECT_ENDPOINT and AZURE_AI_MODEL_DEPLOYMENT_NAME from environment variables.
- Use Azure.Identity authentication suitable for local development.
- Do not hardcode credentials, API keys, endpoint values or deployment names.
- Create FoundryAgentFactory that creates an AIAgent using the current supported API.
- Create a minimal invocation path that sends one prompt and prints the response.
- Keep implementation aligned with installed package versions.
- Build the solution and fix compilation errors.
- Show exact files changed and exact commands/results.
- Do not claim the model call succeeded unless it is actually executed.
~~~

The current official quickstart has used AIProjectClient, AzureCliCredential or DefaultAzureCredential, AsAIAgent(...) and agent.RunAsync(...). Treat this as a version-sensitive pattern, not a guarantee that every installed package exposes identical overloads. Let the compiler and current official documentation guide the implementation.

Reference pattern for discussion:

~~~csharp
using Azure.AI.Projects;
using Azure.Identity;
using Microsoft.Agents.AI;

var endpoint = Environment.GetEnvironmentVariable("FOUNDRY_PROJECT_ENDPOINT")
    ?? throw new InvalidOperationException("FOUNDRY_PROJECT_ENDPOINT is not configured.");

var deployment = Environment.GetEnvironmentVariable("AZURE_AI_MODEL_DEPLOYMENT_NAME")
    ?? throw new InvalidOperationException("AZURE_AI_MODEL_DEPLOYMENT_NAME is not configured.");

AIAgent agent = new AIProjectClient(new Uri(endpoint), new AzureCliCredential())
    .AsAIAgent(
        model: deployment,
        instructions: "You are an engineering assistant. Be precise, evidence-based and explicit about uncertainty.",
        name: "EngineeringAssistant");

var response = await agent.RunAsync(
    "Explain the difference between an agent and a deterministic workflow in two paragraphs.");

Console.WriteLine(response);
~~~

## 8. Invoke and verify

Run the created invocation path/API. Verify:
- The configured deployment responds.
- The terminal does not expose credentials.
- Missing endpoint produces a clear configuration error.
- An incorrect deployment name produces a clear error.
- The actual model call was executed; do not infer success from a successful build.

Try this prompt:

~~~text
Review this requirement:
"Allow a customer to update their preferred contact channel."

Summarise the implementation task, identify five edge cases, and list security/privacy questions that are not answered. Do not invent answers.
~~~

Then challenge it:

~~~text
Challenge your previous response for a regulated banking environment. Identify what could go wrong if the implementation is incomplete, concurrent or exposed to untrusted input. Separate evidence from hypotheses.
~~~

Temperature may affect response variation where supported; it does not guarantee deeper engineering reasoning. Model selection, instructions, context, tools, independent review and evaluation all influence outcomes.

## Checkpoint

You should have a .NET 10 solution, verified Foundry deployment configuration, C# Foundry agent factory and evidence of one actual model invocation. Save architecture/environment details in docs/architecture/day3-agent-architecture.md.
