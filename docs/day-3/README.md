# Day 3 — Bounded agents, orchestration and Microsoft Foundry

## Learning outcomes
By the end of Day 3, you should be able to:
- Distinguish an LLM agent from deterministic application orchestration.
- Explain the host/tool boundary, least privilege, path sandboxing and bounded execution.
- Inspect and run the .NET 8 local agent without granting it unrestricted repository access.
- Design agent-to-agent handoffs using a validated contract rather than free-form conversational state.
- Demonstrate explicit human approval before consequential changes.
- Explain when a live Microsoft Foundry model integration is useful and what must be configured before enabling it.

## Before you start
Complete Day 1 and Day 2. Use the implementation repository:
https://github.com/rohit-tiwari-leo/GenAI-and-Agentic-AI-for-SDLC-Investec

Prerequisites: .NET 8 SDK, Git, VS Code and C# Dev Kit. The local agent path does not require Azure credentials. The live Foundry segment is optional and requires an Azure subscription, Foundry project, deployed chat-capable model, Azure CLI sign-in and appropriate permissions.

## Guides
1. [Concepts and architecture](01-agent-architecture-and-governance.md)
2. [Environment and local agent run](02-environment-and-local-agent.md)
3. [Tool boundary and security lab](03-tool-boundary-and-security-lab.md)
4. [Multi-agent handoff and approval lab](04-multi-agent-handoff-and-approval.md)
5. [Optional Microsoft Foundry integration](05-optional-foundry-integration.md)
6. [End-to-end demonstration and review](06-end-to-end-demo-and-review.md)

## Important implementation boundary
The repository's current local agent is a bounded diagnostics/developer-agent demonstration. Its tools read repository files and run the test suite; it writes a diagnostic report under `artifacts/`. It does not autonomously edit source files, push branches, create pull requests or deploy. Treat the six-agent workflow discussed in the wider bootcamp as an orchestration design and inspect the actual configured agent files in your implementation checkout before claiming a role or capability is executable. The handoff schema is at `schemas/handoff.schema.json`.

## Completion evidence
Keep these as evidence for your engineering review:
- Local agent console output and generated `artifacts/diagnostic-report.json`.
- A written threat analysis for tool inputs and untrusted repository content.
- A valid and an invalid handoff-contract example.
- A recorded human approval decision (or a documented rejection).
- If you complete the optional Foundry segment, record the endpoint/deployment configuration names only; never commit keys, tokens or secrets.

Do not commit generated reports containing customer data or secrets.
