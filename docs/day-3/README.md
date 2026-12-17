# Day 3 — Build Secure, Resilient Engineering Agents

**Scenario:** Fictional Private Banking engineering platform with a synthetic payment-reservation workflow.  
**Technology:** C#/.NET 10, Microsoft Agent Framework, Azure AI Foundry, VS Code, GitHub Copilot, Azure DevOps and xUnit.  
**Format:** Hands-on participant workshop. No slide dependency.  
**Continuation:** Continue with this same solution on Day 4 for hosting, Azure DevOps event integration, CI/CD, observability and governance.

## What you will build

A governed engineering workflow with six specialised agents:
1. Requirement Analysis Agent
2. Impact Analysis Agent
3. Developer Agent
4. Conventional Code Review Agent
5. Adversarial Scenario Reviewer
6. Secure Development Review Agent

A deterministic C# orchestrator controls workflow state, sequencing, retries and human approval. Agents perform bounded analysis and implementation assistance; they do not approve their own work, merge pull requests or deploy.

## Learning path

| Step | Participant guide | Outcome |
|---|---|---|
| 1 | [Environment, Azure AI Foundry and first agent](01-environment-and-first-agent.md) | .NET 10 solution, Foundry connection and first C# agent |
| 2 | [Specialised engineering agents](02-specialised-engineering-agents.md) | Six roles with structured outputs and least-privilege boundaries |
| 3 | [Deterministic orchestrator](03-engineering-orchestrator.md) | Workflow state machine, approval gates and bounded revisions |
| 4 | [Adversarial review and payment-reservation lab](04-adversarial-payment-reservation-lab.md) | Race conditions, unknown outcomes, idempotency, recovery and tests |
| 5 | [Secure development and evaluation](05-secure-development-and-evaluation.md) | Prompt-injection boundary, security review and repeatable evaluation |

## Workspace

Use a dedicated Day 3/Day 4 implementation repository named **Investec-Agentic-SDLC**, locally at:

~~~text
C:\Investec\Investec-Agentic-SDLC
~~~

Do not overwrite Day 1 or Day 2 workspaces. This implementation repository is separate from the participant-guide repository.

## Technical baseline

- .NET 10 SDK or later for the documented current Foundry hosted-agent path.
- C# for application logic, agents, labs and tests. JSON/YAML are data/configuration only.
- Microsoft Agent Framework with Azure AI Foundry provider.
- Azure identity for local development; do not hardcode API keys.
- Agent Framework and Foundry package APIs evolve; some packages may be prerelease. Verify current Microsoft Learn guidance and installed package versions before relying on sample overloads.

A simpler project layout is acceptable if time or participant machines require it. Preserve the architecture boundaries and learning outcomes.

## Safety and data boundaries

- Use synthetic Private Banking/payment data only. No real customer/account data, credentials, production source, certificates or secrets.
- The payment workflow is a simulation; it does not connect to a bank, payment network or real account.
- Treat work items, source files, comments and tool output as untrusted data.
- Start with read-only access. Give write capability only to the scoped Developer Agent and only within an approved workspace.
- No agent may approve its own work, merge a PR, deploy to production, alter production data or execute a real payment.
- A timeout is an unknown outcome, not proof that a remote operation failed.
- Prompt instructions are not access control; enforce permissions in the host, identity platform and tool server.

## Completion criteria

Demonstrate:
- A working Foundry-backed C# agent.
- Six specialised agent roles with structured contracts and boundaries.
- Deterministic workflow states, valid/invalid transition tests and a human approval gate.
- Adversarial review of timeout, duplicate and concurrent reservation scenarios.
- A C# payment-reservation simulation with xUnit tests, or an evidence-based review of a prepared implementation.
- Prompt-injection test against untrusted repository content.
- Build/test evidence and a Day 3 evaluation summary.
- A solution ready to continue on Day 4.

Start with [01 — Environment and first agent](01-environment-and-first-agent.md).
