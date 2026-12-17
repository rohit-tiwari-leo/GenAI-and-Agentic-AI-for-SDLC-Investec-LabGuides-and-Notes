# 05 — Lab: Implement, Build and Run the OrderRefund Application

## Objective

Use GitHub Copilot to implement or refine the approved plan, then independently build, test and exercise the C#/.NET 8 application. The solution includes both the API and a Blazor Interactive Server operations portal.

> The repository may already contain much of the starter implementation. Inspect the current code and test results first. Do not regenerate working code merely to demonstrate code generation.

## Step 1 — Establish a clean baseline

Open a terminal at the implementation repository root:

~~~powershell
git status
dotnet --info
dotnet restore OrderRefund.Api.sln
dotnet build OrderRefund.Api.sln --configuration Release -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release
~~~

Record SDK/runtime versions, build result, test count and failures. If the baseline fails, diagnose it before asking Copilot to add features.

## Step 2 — Ground Copilot in the approved artifacts

Open Copilot Agent Mode and provide:
- docs/spec.md
- docs/plan.md
- relevant source files under src/OrderRefund.Api/
- relevant tests under tests/OrderRefund.Tests/

Prompt:

~~~text
Implement only the approved work in docs/plan.md against docs/spec.md.

Before editing:
1. Inspect the working tree and relevant source files.
2. Identify which requirements are already implemented.
3. List the files you propose to change and why.

Constraints:
- Target the existing .NET 8 solution and C# conventions.
- Keep business rules in the appropriate service/domain layer.
- Use decimal for currency and MidpointRounding.AwayFromZero where specified.
- Use injected TimeProvider for time-dependent behaviour.
- Propagate CancellationToken through asynchronous operations.
- Return ProblemDetails for HTTP errors without stack traces or secrets.
- Preserve structured logs; do not log PII or credentials.
- Do not introduce a real payment provider, database or production deployment.
- Do not weaken or remove an acceptance criterion to make tests pass.

Work in small, reviewable changes. Add/update tests mapped to FR/AC.
After each logical change, explain the code and tests changed.
Do not commit or push.
~~~

## Step 3 — Review the generated diff

Inspect every modified file in VS Code Source Control. For each change, ask:
- Does it implement a confirmed requirement?
- Does it preserve the existing architecture?
- Are error cases handled?
- Is cancellation propagated?
- Is sensitive data excluded from logs?
- Do tests assert exact behaviour rather than merely checking for non-null values?

Reject unrelated changes and changes that alter business policy without approval.

## Step 4 — Build and test

~~~powershell
dotnet format OrderRefund.Api.sln --verify-no-changes
dotnet build OrderRefund.Api.sln --configuration Release -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release --no-build
~~~

If formatting reports differences, inspect them before applying formatting. A formatting failure is not automatically a business-logic failure.

## Step 5 — Start the application

~~~powershell
dotnet run --project src/OrderRefund.Api
~~~

Use the exact URL printed by ASP.NET Core. The API and portal may use different ports depending on launch settings; do not assume a fixed port if the terminal reports another.

In a second terminal, call the health endpoint using the actual host/port:

~~~powershell
curl -i http://localhost:5000/health
~~~

Expected: HTTP 200 and a healthy response. Replace the port if Kestrel printed a different one.

## Step 6 — Explore the Blazor operations portal

Open the root URL printed by the application in your browser.

1. **Overview:** inspect the dashboard, illustrative KPI cards, sample orders and policy summary.
2. **Orders:** browse/search the seeded catalogue. Identify standard, digital and final-sale examples.
3. **Process a refund:** select an order, enter quantity, choose defective/non-defective and submit a request.
4. Inspect the decision/rejection shown by the UI.
5. Explain which C# service owns the business decision.

Architecture point: the Blazor UI collects input and presents results. It does not own the refund policy. The same C# refund service supports the API and UI.

Training limitations: dashboard KPIs are illustrative; orders and refund ledger are in-memory training data; the ledger resets when the process restarts; no real payment is issued.

## Step 7 — Verify the API using the supplied requests

Open samples/OrderRefund.http with the REST Client extension. Execute the standard and defective examples, then the negative cases.

Verify the actual response status, content type and body against docs/spec.md. Use a unique idempotency key for each independent successful request. Do not copy a sample payload blindly if its IDs differ from the seeded data in your current branch.

Expected business calculations for the training examples:
- Eligible $100 non-defective item: 15% fee = $15; refund = $85.
- Eligible $100 defective item: fee = $0; refund = $100.
- $10.10 gross at 15% fee: fee rounds to $1.52 under MidpointRounding.AwayFromZero.

## Step 8 — Inspect the implementation

Open the actual refund service and explain:
- where input validation occurs;
- how order/item lookup works;
- how the 30-day UTC boundary is enforced;
- how digital/final-sale exclusions are applied;
- how fee and refund amounts are calculated;
- how duplicate idempotency keys are handled;
- how the decision is logged.

Inspect the API exception handler and explain how domain exceptions map to HTTP responses. Verify runtime behaviour instead of assuming endpoint metadata alone proves a status mapping.

## Expected deliverables

- Reviewed code changes and diff.
- Successful warning-free Release build.
- Passing test suite.
- Health endpoint response.
- Standard and defective refund outcomes through API or portal.
- Negative scenarios checked against the specification.
- Notes on limitations and unresolved issues.
