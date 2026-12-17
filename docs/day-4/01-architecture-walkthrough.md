# 01 — Architecture Walkthrough

## Goal

Explain how the Day 3 implementation moves a work item through specialised agents under deterministic C# control, and identify identity, data and approval boundaries.

## Architecture at a glance

~~~text
Azure DevOps work item
        |
        v
.NET 10 Blazor/API — EngineeringWorkflowService + state machine
        |
        +-- Requirement Analysis Agent
        +-- Bounded local repository context provider
        +-- Impact Analysis Agent
        |       +-- human specification approval
        +-- Developer Agent (proposal only)
        +-- configured local build and test runner
        +-- Conventional Code Review Agent
        +-- Adversarial Scenario Reviewer
        +-- Secure Development Review Agent
                +-- human delivery approval
                        v
                 ReadyForPullRequest
~~~

The agents use Azure AI Foundry. The orchestrator owns order and state transitions; model output cannot approve a transition. The local repository context provider reads a bounded set of C# source files and redacts sensitive patterns before passing context to agents.

## Guided walkthrough

1. Open the implementation solution and locate:
   - <code>src/Investec.AgenticSdlc.Api/Program.cs</code>
   - <code>src/Investec.AgenticSdlc.Api/Pages/Home.razor</code>
   - <code>src/Investec.AgenticSdlc.Application/EngineeringWorkflowService.cs</code>
   - <code>src/Investec.AgenticSdlc.Application/EngineeringWorkflowStateMachine.cs</code>
   - <code>src/Investec.AgenticSdlc.Agents/</code>
2. In <code>Home.razor</code>, show the work-item input, six agent rows, status polling and transition timeline.
3. In <code>Program.cs</code>, trace workflow-start and status routes.
4. In <code>EngineeringWorkflowService</code>, trace retrieval → requirement analysis → repository context → impact analysis → specification approval.
5. Trace the post-approval path: proposal → configured build/tests → code, adversarial and security reviews → delivery approval.
6. In the state machine, show that approval states require a human actor. Inspect an invalid-transition test.
7. Identify Azure DevOps, Foundry and local development identities. Access to one service does not imply access to the others.

## Checkpoint questions

- Which parts are deterministic application code and which call a model?
- What data comes from ADO? Which repository files enter agent context?
- Which transitions require human decisions?
- What happens if an agent returns malformed structured output or a tool call fails?
- Does <code>ReadyForPullRequest</code> create a PR?

## Expected outcome

Participants can draw the flow, explain each handoff and state its limits: the orchestrator does not create a PR, merge code or deploy. The Developer Agent proposes a patch; configured checks currently run against the workspace without applying that proposal.

## Troubleshooting

- **No agent response:** check Foundry endpoint, deployment, tenant, device sign-in and API terminal errors.
- **ADO item unavailable:** verify the DevOps identity, organization, project and ID. Use an approved synthetic item.
- **Unexpected context files:** inspect bounded source selection. Stop if secrets or unrelated data appear.
- **UI shows status only:** use API responses in Activities 02 and 04 to inspect structured details.
