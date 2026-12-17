# 02 — Spec-Driven Workflow

## Purpose

A work item is often incomplete or ambiguous. This activity shows how the first two agents turn a work-item record into a reviewable analysis package, why that package needs human review, and how the workflow prevents the Developer Agent from starting too early.

## Learning objectives

You will learn to:

- Distinguish a raw work item from validated structured requirement and impact outputs.
- Review agent findings against their source rather than accepting fluent text as proof.
- Identify unknowns that need a product owner or architect.
- Verify that an approval is recorded by a human actor.
- Recognize what this implementation calls its specification and what it does not yet produce.

## What “spec-driven” means in this implementation

The current application does not create a separate Markdown specification file. Its reviewable preparation package contains:

1. A work item retrieved from Azure DevOps and redacted for sensitive patterns.
2. A Requirement Analysis result that extracts objective, scope, out-of-scope behavior, acceptance criteria, unknowns and clarification questions.
3. An Impact Analysis result that maps the approved requirement to supplied repository files, symbols, contracts and dependency metadata.
4. A workflow state of <code>AwaitingSpecificationApproval</code>.

The package is “spec-driven” because later implementation work is based on these validated results and must wait for human approval. Participants should not tell the audience that a standalone specification document is generated; that is not what the current code does.

## How the analysis handoff works

~~~text
ADO work item
   -> sensitive-content redaction
   -> Requirement Analysis Agent
   -> structured result validation
   -> bounded local repository context
   -> Impact Analysis Agent
   -> structured impact validation
   -> AwaitingSpecificationApproval
~~~ 

Each arrow is a handoff. If a result is missing, malformed or inconsistent with the requested work item ID, the workflow stops rather than passing invalid data downstream.

## Start the local API

Open VS Code on the implementation checkout at <code>C:\Investec\Investec-Agentic-SDLC</code>. In a terminal:

~~~powershell
dotnet --version
dotnet run --project src/Investec.AgenticSdlc.Api --urls http://localhost:5080
~~~

The version should be .NET 10 or later for this solution. Keep this terminal running. The UI is at <http://localhost:5080> and defaults to work item 3.

Use a second PowerShell terminal for detailed output. The synchronous preparation endpoint returns the requirement and impact structures:

~~~powershell
$api = "http://localhost:5080"
$body = @{ workItemId = "3" } | ConvertTo-Json
$preparation = Invoke-RestMethod -Method Post -Uri "$api/api/workflows" -ContentType "application/json" -Body $body

$preparation.workflow.currentState
$preparation.requirement | ConvertTo-Json -Depth 12
$preparation.impact | ConvertTo-Json -Depth 12
~~~

The call can take time because it calls ADO, Foundry agents and local repository-context code. If device sign-in is required, use the account intended for Foundry or DevOps as instructed by the environment. Never paste a device code into a shared guide or commit it.

Expected state: <code>AwaitingSpecificationApproval</code>. If the call fails, inspect the API terminal and response before retrying.

## How to review the requirement

Compare the structure to the actual ADO work item:

- **WorkItemId:** Does it match the item requested?
- **Summary and BusinessObjective:** Are they supported by the title and description?
- **Scope:** Does every item describe behavior the source explicitly requests?
- **OutOfScope:** Are exclusions stated in the source, or did the model invent them?
- **AcceptanceCriteria:** Are the criteria all represented? Are identifiers preserved exactly?
- **NonFunctionalRequirements:** Are these requirements genuinely stated, rather than inferred?
- **Unknowns:** Are missing, ambiguous or contradictory areas named?
- **ClarificationQuestions:** Could a product owner answer each question clearly?
- **Security and reliability questions:** Are these questions rather than unapproved implementation decisions?

A clear, polished sentence can still be wrong. For every important claim, point back to the ADO field or criterion that supports it.

## How to review the impact analysis

Use the repository evidence supplied in the impact report:

- Are paths, symbols and dependencies real files or symbols in the current checkout?
- Does the report separate confirmed impact from possible impact?
- Are proposed tests linked to requirements or risks?
- Does it acknowledge missing context?
- Does it avoid claiming cross-repository knowledge when that repository was not supplied?

Impact analysis is not a guarantee that every affected service has been found. Missing repositories, API contracts or runtime evidence should appear as limitations.

## Demonstrate the approval gate

A state machine is a control boundary, not just a progress label. Try to continue before approval:

~~~powershell
$workflowId = $preparation.workflow.instanceId
try {
  Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/continue"
} catch {
  "Expected gate response: $($_.Exception.Message)"
}
~~~

Expected result: the continuation request is rejected because the workflow has not recorded a human specification approval. It must not invoke the Developer Agent.

If the error is unclear, poll the workflow status:

~~~powershell
Invoke-RestMethod -Method Get -Uri "$api/api/workflows/$workflowId" | ConvertTo-Json -Depth 10
~~~

The current state should still be <code>AwaitingSpecificationApproval</code>.

Only after reviewing the package should a participant record approval:

~~~powershell
$decision = @{ actorId = "participant-reviewer"; reason = "Reviewed the requirement and impact evidence; approve the bounded proposal stage." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/specification-approval" -ContentType "application/json" -Body $decision
~~~

This records the human decision. It does not automatically continue the workflow. Activity 04 performs that continuation explicitly.

## Guided exercise: approval or clarification?

In pairs, choose one requirement output and answer:

1. Which exact ADO text supports the summary?
2. Which acceptance criterion is the most important to preserve?
3. Name one unknown that could change the implementation.
4. Would you approve, request clarification, or reject? Explain the evidence needed.
5. What could go wrong if the Developer Agent started before this review?

A good discussion separates an agent’s useful observation from a decision that belongs to a product owner, architect or reviewer.

## Checkpoint

You should be able to show the structured output, cite source evidence, name an unknown, demonstrate blocked continuation before approval and explain why an approved state is not equivalent to an agent saying “approved.”

## Current implementation limits

- The Blazor page starts and polls a workflow; it does not display an approval form or full structured requirement/impact report.
- The preparation result and workflow state are in memory. Do not restart the API between preparation and continuation.
- The current UI/API does not expose specification revision or rejection controls, although the state-machine design has related concepts and tests.
- This flow does not write the preparation package to a separate versioned specification file.

Do not describe unavailable UI controls as working features.
