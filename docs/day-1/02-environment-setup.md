# 02 — Environment and OrderRefund Application Setup

## Required tools

| Tool | Purpose | Verification |
|---|---|---|
| Git | Clone and manage source changes | git --version |
| .NET 8 SDK | Restore, build and test | dotnet --list-sdks |
| .NET 8 runtime / ASP.NET Core runtime | Run the application | dotnet --list-runtimes |
| Visual Studio Code | Editor and integrated terminal | code --version |
| C# Dev Kit | C# project navigation/debugging | VS Code Extensions |
| GitHub Copilot + Copilot Chat | Chat and Agent Mode | Sign-in and access check |
| REST Client extension | Send .http requests | Open samples/OrderRefund.http |

## 1. Verify .NET

The implementation repository targets net8.0. A newer SDK may build it if the repository global.json allows roll-forward, but the .NET 8 runtime (including ASP.NET Core Runtime 8) is still required to run it.

~~~powershell
dotnet --info
dotnet --list-sdks
dotnet --list-runtimes
git --version
code --version
~~~

If the required runtime is missing, install the approved .NET 8 runtime/SDK. Do not change global.json simply to bypass an environment issue.

## 2. Configure VS Code

Install:
- C# Dev Kit (Microsoft).
- GitHub Copilot.
- GitHub Copilot Chat.
- REST Client (recommended).

Sign in to the GitHub account that has access to Copilot and the training repository. Confirm Chat and Agent Mode are available in the installed experience.

## 3. Clone the implementation repository

~~~powershell
git clone https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec.git
Set-Location GenAI-and-Agentic-AI-for-SDLC-Investec
code .
~~~

If you are using a personal fork or participant branch, use that repository URL instead. Open the repository root containing OrderRefund.Api.sln.

## 4. Verify the starter baseline

~~~powershell
dotnet restore OrderRefund.Api.sln
dotnet build OrderRefund.Api.sln --configuration Release -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release
~~~

Record SDK/runtime versions, build result and test result. If the baseline fails, diagnose it before asking Copilot to add or change features.

## 5. Verify Copilot context

Open Copilot Chat and ask:

~~~text
Summarise the purpose and architecture of this repository.
Do not modify any files.
Cite the actual source paths you inspected.
Distinguish observed facts from assumptions.
~~~

Check that the response references real files and accurately describes the solution.

## 6. Know the application before the lab

The solution includes a Blazor Interactive Server portal in the ASP.NET Core application:
- **Overview:** illustrative KPI cards, recent sample orders and refund-policy summary.
- **Orders:** seeded sample order catalogue and search.
- **Process a refund:** select an order, enter quantity, choose defective/non-defective and submit.

The portal calls the C# refund service. It is not a separate React or Angular application. Dashboard KPIs are illustrative; orders and refund ledger are in-memory training data; the ledger resets when the application restarts; no real payment is issued.

## Troubleshooting

**SDK/runtime not found:** check dotnet --list-sdks, dotnet --list-runtimes and the repository global.json.

**VS Code does not recognise the solution:** open the repository root, not only src; reload the window after installing C# Dev Kit.

**Copilot Chat unavailable:** confirm the expected GitHub identity, active Copilot access and enabled extension.

**Restore fails:** inspect the first NuGet error and network/proxy configuration. Do not delete project files or change package versions as a first step.

## Security

Never add .env files, tokens, passwords, certificates, cloud keys or personal access tokens to Git. Do not paste secrets or real customer information into Copilot prompts.
