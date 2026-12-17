# Day 4 — Validate and Demonstrate the Agentic SDLC Workflow

**Scenario:** Continue the synthetic Private Banking engineering workflow built in the Day 3 implementation workspace.  
**Technology:** C#/.NET 10, Microsoft Agent Framework, Azure AI Foundry, Azure DevOps, Vally, VS Code and GitHub Copilot.  
**Format:** Participant walkthroughs, hands-on evaluation and controlled end-to-end validation.  
**Emphasis:** Show what the system does, the evidence it produces, and where human decisions remain required.

## Learning path

Follow this order during the six-hour session. Parentheses show each activity's original number in the planning list.

| Sequence | Activity | Outcome |
|---|---|---|
| 1 | [Architecture walkthrough](01-architecture-walkthrough.md) (activity 1) | Explain the agents, deterministic orchestration, integrations and trust boundaries. |
| 2 | [Spec-driven workflow](02-spec-driven-workflow.md) (activity 4) | Inspect requirement/impact outputs and the specification approval gate. |
| 3 | [Requirement agent evaluation](03-agent-evaluations.md) (activity 2) | Run three Vally scenarios and compare expected checks with actual output. |
| 4 | [End-to-end workflow validation](04-end-to-end-validation.md) (activity 3) | Trace handoffs, structured outputs, failures and human approvals. |
| 5 | [CI/CD readiness](05-cicd-readiness.md) (activity 5) | Explain the safe CI/CD path and identify what is configured today. |

There is no capstone activity in this agenda.

## Proposed six-hour schedule

| Session | Time |
|---|---:|
| Architecture walkthrough | 45 min |
| Spec-driven workflow | 60 min |
| Requirement agent evaluation | 60 min |
| End-to-end workflow validation | 120 min |
| CI/CD readiness discussion | 30 min |
| Breaks and lunch | 45 min |
| **Total** | **6 hours** |

Adjust breaks and demo pacing to the cohort while keeping the five-activity order.

## Workspaces and prerequisites

The participant-guide repository and implementation repository are separate.

- **This repository:** participant guides and facilitator notes.
- **Implementation workspace:** <code>C:\Investec\Investec-Agentic-SDLC</code>, the Azure Repos project used for the Day 3/Day 4 application.
- **Evaluation project:** <code>C:\Investec\Investec-Agentic-SDLC\evaluations\requirement-analysis</code>.

Before starting, verify .NET 10, Node.js 22.15 or later, npm, Foundry settings and the correct ADO/Foundry identities. Confirm work item 3 is available, or select another approved synthetic training item. Use synthetic data only; never copy credentials or tokens into source, guides, prompts or screenshots.

## What the local implementation currently demonstrates

The application contains six roles: Requirement Analysis, Impact Analysis, Developer, Code Review, Adversarial Review and Security Review. The deterministic workflow retrieves an ADO item, performs requirement and impact analysis, and pauses at <code>AwaitingSpecificationApproval</code>. After human approval it produces a bounded developer proposal, runs configured local build/tests and invokes three review agents. A second human decision is required before <code>ReadyForPullRequest</code>.

The Blazor page starts a workflow and polls its state. Approval and continuation are currently exercised through local API routes. Workflow state and preparation results are in memory; keep the API process running through the demonstration.

The configured test runner checks the current working tree; it does not apply the developer's proposed patch. <code>ReadyForPullRequest</code> does not create a PR.

## Evidence to retain

Capture only synthetic evidence: architecture/UI screenshots with no tokens visible, fresh Vally reports, workflow IDs and transition history, approval decisions, test output, review summaries and failures with recovery actions.

See [Facilitator notes](facilitator-notes.md) for the talk track, timing and safeguards.
