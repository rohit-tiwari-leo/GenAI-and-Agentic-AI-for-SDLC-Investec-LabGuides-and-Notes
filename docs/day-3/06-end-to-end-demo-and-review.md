# 06 — End-to-end demonstration and review

## Demonstration sequence
Use the implementation repository and the running .NET solution from the previous guides.

### 1. Establish the baseline
Show the architecture and explain the separation between the API, local agent, tools, diagnostic artifact and human decision point. Run:

```bash
dotnet build OrderRefund.Api.sln --configuration Release --no-restore -warnaserror
dotnet test OrderRefund.Api.sln --configuration Release --no-build
```

State the actual results from the terminal.

### 2. Run the bounded agent
```bash
dotnet run --project src/OrderRefund.Agent
```

Show the files read, test tool invocation, exit code, diagnostic report and approval reminder. Open `artifacts/diagnostic-report.json`.

Explain that the report is a hypothesis/evidence artifact, not a patch and not an authorization.

### 3. Explain the multi-agent design
Walk through requirement analysis, impact analysis, specification, planning/development, testing and review. For each role, state:
- Input contract.
- Output contract.
- Allowed tools and data.
- Prohibited actions.
- Quality criteria.
- Handoff and approval owner.

Show `schemas/handoff.schema.json`. Demonstrate why a reviewer PASS and `humanApproved: true` are separate conditions.

### 4. Show the governance gate
Use a sample handoff with `humanApproved: false` and explain that it cannot authorize merge/deployment. Then describe the evidence and identity required for a real approval. Do not fabricate an application UI or state transition that is not implemented in the current checkout.

### 5. Optional Foundry segment
If the project and deployment are configured, demonstrate the live model call using the validated current SDK/API path. Show the host's tool policy and how model output is validated before any tool action. Do not expose credentials. If Foundry is not configured, explain the integration boundary and continue with the deterministic local agent.

## Suggested leader-level discussion
1. Which workflow decisions should remain deterministic?
2. Where can model judgement add value, and how will it be evaluated?
3. What is the maximum allowed autonomy for each agent?
4. How are prompt injection and data leakage addressed?
5. How are model, prompt, tool and schema versions recorded?
6. What happens on timeout, malformed output, tool failure or exhausted retries?
7. Who is accountable for approval, rollback and incident response?
8. What measurable delivery outcome justifies the operational cost?

## Day 3 exit criteria
- You can run the .NET local agent and inspect its report.
- You can explain the exact tool boundary and its limitations.
- You can interpret the handoff JSON Schema and identify what still needs runtime enforcement.
- You can explain why reviewer verdict and human approval are distinct.
- You can describe the optional Foundry integration without confusing IDE MCP access with application-level connectivity.
