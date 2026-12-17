# 01 — Architecture Walkthrough

## Purpose

Before running an AI workflow, understand its parts and their boundaries. This walkthrough connects the user interface, HTTP API, deterministic C# orchestrator, agent implementations, external services and local test runner.

## Learning objectives

After this activity, participants should be able to:

- Draw the main request and response path.
- Explain why the orchestrator controls order instead of asking an agent to run the whole workflow.
- Identify which steps call Azure AI Foundry and which steps are local deterministic code.
- Explain both human approval gates.
- Identify what the implementation does not do: apply the Developer Agent patch, open a PR, merge code or deploy.

## Architecture at a glance

~~~text
Participant
   |
   v
Blazor UI / ASP.NET Core API
   |                         \
   |                          \ status polling
   v                           v
EngineeringWorkflowService --> Workflow state machine
   |
   +--> Azure DevOps provider: fetch work item
   |
   +--> Requirement Analysis Agent ----\
   |                                    \
   +--> Local repository context         --> Azure AI Foundry model
   |                                    /
   +--> Impact Analysis Agent ----------/
   |
   +--> Await human specification approval
   |
   +--> Developer Agent: bounded patch proposal
   |
   +--> Local configured build and unit tests
   |
   +--> Code Review Agent
   +--> Adversarial Scenario Reviewer
   +--> Secure Development Review Agent
   |
   +--> Await human delivery approval
   |
   v
ReadyForPullRequest state
~~~ 

This drawing separates four ideas that are often conflated:

- **The UI** accepts a work-item ID and displays status.
- **The orchestrator** invokes stages in a fixed order and moves state only through allowed transitions.
- **Agents** analyze supplied context and return structured data or proposals.
- **The host/application** enforces identity, file scope, approval requirements and what commands can run.

An instruction in an agent prompt is not an access-control mechanism. The host application and identity permissions must enforce the actual boundary.

## The six agent roles

| Agent | Main responsibility | Expected output | What it should not do |
|---|---|---|---|
| Requirement Analysis | Extract intent, scope, criteria, unknowns and questions from the ADO work item. | Validated requirement structure. | Invent missing requirements, approve its own analysis or modify systems. |
| Impact Analysis | Map the requirement to supplied repository files, symbols, contracts and dependencies. | Evidence-linked impact report and test impact. | Claim dependencies it could not inspect. |
| Developer | Propose a bounded implementation based on approved requirement and impact. | File-change proposal, rationale and approval need. | Expand beyond approved paths or approve its own change. |
| Conventional Code Review | Assess the proposed change for quality and maintainability. | Structured code-review findings. | Change code or silently resolve a finding. |
| Adversarial Scenario Reviewer | Consider failures, concurrency and misuse scenarios. | Structured adversarial review. | Treat a hypothetical failure as an observed production incident. |
| Secure Development Review | Review trust boundaries and security controls. | Structured security review. | Claim compliance or replace a human security decision. |

The agents share a Foundry model deployment, but a shared model does not make their responsibilities interchangeable. Separate roles help focus review questions; deterministic sequencing and output validation still matter.

## Workflow states

The state machine records the workflow’s progress. Names are literal enum values in this implementation.

~~~text
Received
  -> RequirementAnalysed
  -> ImpactAnalysed
  -> AwaitingSpecificationApproval
  -> ApprovedForImplementation
  -> ImplementationProposed
  -> BuildAndTestsCompleted
  -> ReviewCompleted
  -> AwaitingDeliveryApproval
  -> ReadyForPullRequest

At relevant points, a human may reject the workflow.
A failed provider, malformed result or failed configured check moves it to Failed.
~~~

The first gate separates analysis from implementation. The second gate separates review evidence from readiness for a PR. An agent cannot set either approval state simply by returning “approved” in its text.

## Guided source walkthrough

Open the solution at <code>C:\Investec\Investec-Agentic-SDLC</code> in VS Code. Start with these files:

| File | What to inspect |
|---|---|
| <code>src/Investec.AgenticSdlc.Api/Pages/Home.razor</code> | Work-item input, six agent rows, start request, status polling and timeline. |
| <code>src/Investec.AgenticSdlc.Api/Program.cs</code> | API route registration and dependency wiring. |
| <code>src/Investec.AgenticSdlc.Application/EngineeringWorkflowService.cs</code> | Ordered handoffs, validation and failure handling. |
| <code>src/Investec.AgenticSdlc.Application/EngineeringWorkflowStateMachine.cs</code> | Allowed transitions and human-actor requirements. |
| <code>src/Investec.AgenticSdlc.Api/LocalWorkflowRuntime.cs</code> | Local repository context collection and allowlisted build/test commands. |
| <code>src/Investec.AgenticSdlc.Agents/</code> | Agent roles and structured input/output contracts. |

Walkthrough:

1. Start at the UI’s Run workflow action. It posts a work-item ID to the API and receives a workflow ID.
2. Explain that the UI polls the status route; it does not itself decide which agent to run.
3. Follow the API route into <code>EngineeringWorkflowService.StartAsync</code>.
4. Trace ADO retrieval, sensitive-content redaction, requirement analysis and validation.
5. Trace repository-context collection and impact analysis. Explain that an agent can only reason over context the application supplies.
6. Find the transition to <code>AwaitingSpecificationApproval</code> and pause. Ask the group why implementation should wait.
7. Follow the approved continuation: Developer proposal, configured local checks, then code, adversarial and security reviews.
8. Find <code>AwaitingDeliveryApproval</code> and the human-only transition to <code>ReadyForPullRequest</code>.

## Identity and trust boundaries

There are three distinct identity contexts in the workshop:

- Azure Portal and Azure AI Foundry use the designated personal Microsoft account/tenant.
- Azure DevOps uses the designated corporate enterprise account.
- GitHub Copilot in VS Code uses the designated personal GitHub account.

The C# application obtains Foundry and DevOps credentials through their configured credential flows. Do not put passwords, access tokens, PATs or API keys in source code, prompts, evaluation fixtures or screenshots.

Work-item descriptions and repository files are untrusted input. The application redacts sensitive patterns and bounds repository context, while agents are instructed to treat embedded instructions as data. Discuss the difference between prompt guidance and host-enforced capability: prompt text cannot grant or revoke filesystem or service permissions.

## Checkpoint discussion

Ask participants to explain, in their own words:

1. Which operations are deterministic?
2. Which operations rely on an LLM response?
3. Who decides that the requirement is ready for implementation?
4. What evidence should a reviewer inspect before approving?
5. What is the meaning of <code>ReadyForPullRequest</code>?
6. Which files or credentials must never enter an agent context?

A useful answer distinguishes “the model recommended it” from “the application validated it” and from “a human approved it.”

## Expected outcome

Each participant can draw the workflow and explain the six agent boundaries, deterministic state transitions, two approval gates, external dependencies and local execution boundary.

## Troubleshooting

- **Foundry call fails:** verify endpoint, model deployment, tenant, current identity and API terminal message.
- **ADO lookup fails:** verify the DevOps identity, organization, project and item ID. Try another approved synthetic item only after confirming access.
- **Malformed JSON or missing fields:** the application should reject it and stop at failure. Capture the error; do not hand-edit the response and proceed.
- **Unexpected repository context:** stop and inspect the context provider’s selection/redaction before sending data to a model.
- **UI shows status but not full analysis:** use the synchronous API response demonstrated in Activity 02; the current UI focuses on workflow progress.
