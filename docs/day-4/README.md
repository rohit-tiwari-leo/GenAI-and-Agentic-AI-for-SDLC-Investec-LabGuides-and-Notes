# Day 4 — Validate and Demonstrate the Agentic SDLC Workflow

**Scenario:** Continue the synthetic Private Banking engineering workflow created in the Day 3 implementation workspace.  
**Technology:** C#/.NET 10, Microsoft Agent Framework, Azure AI Foundry, Azure DevOps, Vally, VS Code and GitHub Copilot.  
**Audience:** Participants who have completed, or reviewed, the Day 3 implementation guides.  
**Session emphasis:** Explain what the system does, inspect its evidence, evaluate one agent, and verify human controls across the workflow.

Day 4 is not a code-generation showcase. It is a guided review of the working system and its limits. Participants should be able to describe how a work item flows through the application, challenge the outputs, and distinguish demonstrated behavior from proposed future work.

## Learning outcomes

By the end of this guide, participants should be able to:

1. Explain the six agent roles and the deterministic orchestrator that controls their order.
2. Describe how a work item is converted into structured requirement and impact outputs.
3. Run three repeatable evaluations of the Requirement Analysis Agent and interpret expected-versus-actual checks.
4. Validate workflow handoffs, failure paths and both human approval gates.
5. Explain a safe CI/CD approach and identify which pieces are not configured in this local demonstration.

## Learning path

Follow the requested sequence. The activity numbers in parentheses refer to the original planning list.

| Sequence | Activity | Original item | What participants will do |
|---|---|---:|---|
| 1 | [Architecture walkthrough](01-architecture-walkthrough.md) | 1 | Trace services, agents, data, identity and state transitions. |
| 2 | [Spec-driven workflow](02-spec-driven-workflow.md) | 4 | Inspect the analysis package and verify the specification gate. |
| 3 | [Requirement agent evaluation](03-agent-evaluations.md) | 2 | Run the Vally suite for only the first agent. |
| 4 | [End-to-end workflow validation](04-end-to-end-validation.md) | 3 | Exercise ADO retrieval through final approval. |
| 5 | [CI/CD readiness](05-cicd-readiness.md) | 5 | Review a safe CI path and discuss deployment controls. |

The sixth activity, capstone and handover, is not part of this Day 4 agenda.

## Proposed six-hour schedule

| Session | Duration | Focus |
|---|---:|---|
| Architecture walkthrough | 45 min | Understand the system before running it. |
| Spec-driven workflow | 60 min | Review structured outputs and the first approval gate. |
| Requirement agent evaluation | 60 min | Execute three synthetic cases and inspect the Vally report. |
| End-to-end workflow validation | 120 min | Trace handoffs, failure behavior, reviews and human decisions. |
| CI/CD readiness | 30 min | Explain readiness and safe next steps if asked. |
| Breaks and lunch | 45 min | Adjust to the cohort. |
| **Total** | **6 hours** | |

If the live Foundry service is slow, shorten discussion and use clearly labelled prior evidence. Do not skip the approval checks or present a previous run as a fresh result.

## Repositories and workspaces

There are two separate repositories:

- **Participant-guide repository:** this repository. It contains instructions and notes.
- **Implementation repository:** the Azure Repos project used for the Day 3/Day 4 solution, checked out locally at <code>C:\Investec\Investec-Agentic-SDLC</code>.

The Vally project is inside the implementation checkout at <code>evaluations/requirement-analysis</code>. Keep code, reports and secrets in the designated private training workspace. Do not upload private work-item content or evaluation artifacts to this public guide repository.

## Prerequisites

Before the session, verify:

- The .NET 10 SDK is installed and the solution builds.
- Node.js 22.15 or later and npm are available for Vally.
- The API development settings point to the approved Foundry project and deployment.
- The facilitator has access to the Azure DevOps training organization and Foundry tenant using their assigned identities.
- The sample work item is available. Work item 3 is the default; use another approved synthetic training item if needed.
- The local API can run at <code>http://localhost:5080</code>.
- No terminal or browser that exposes device codes, tokens or credentials will be shared on screen.

Azure DevOps and Foundry use separate identities in this workshop. Confirm the account used for each service; a successful sign-in to one product does not guarantee access to another.

## The solution in one view

The local application has a Blazor web page and HTTP API. It asks the orchestrator to retrieve a work item, prepare structured requirement and impact analysis, and stop at a human approval gate. After approval, it produces an implementation proposal, runs configured local checks, calls three review agents, and waits for a second human decision.

The main roles are:

1. Requirement Analysis Agent
2. Impact Analysis Agent
3. Developer Agent
4. Conventional Code Review Agent
5. Adversarial Scenario Reviewer
6. Secure Development Review Agent

The orchestrator is ordinary application code. It decides which stage runs next and checks whether a transition is allowed. Agents provide bounded analysis or proposals; they do not authorize their own outputs.

## Important implementation boundaries

The guides describe the code that exists today:

- The Blazor page starts a workflow and polls its state. Approval decisions and continuation are currently demonstrated through HTTP API routes.
- Workflow state and preparation data are stored in memory. Keep the API process running while moving through a workflow.
- The developer agent returns a proposed patch. The configured build and unit-test runner checks the current workspace; it does not apply that proposal first.
- The final <code>ReadyForPullRequest</code> state means the workflow is ready for a PR step. This application does not create, approve or merge a PR.
- The evaluation suite tests only the Requirement Analysis Agent. It is not an evaluation of all six agents.
- The local repository does not currently contain a configured CI/CD pipeline. Activity 5 is a readiness discussion and example CI outline.

Use the phrase “the system demonstrates” only for behavior that was actually run and observed. Label recommendations and future plans as such.

## Evidence and learning record

For each activity, note:

- What input was used. Keep it synthetic and record only the work-item ID where possible.
- What output or transition was expected.
- What was observed.
- Whether a deterministic check passed.
- What still required human interpretation.
- Any failure, recovery action or limitation.

The facilitator notes include a talk track, expected misconceptions and fallback options. Begin with [01 — Architecture Walkthrough](01-architecture-walkthrough.md).
