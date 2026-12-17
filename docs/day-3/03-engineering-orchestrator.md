# 03 — Build the Deterministic Engineering Orchestrator

## Goal

Coordinate specialised agents using deterministic C# application code. The orchestrator owns workflow order, state transitions, approval gates, retry limits and failure handling. Agents do not decide whether mandatory gates can be skipped.

## 1. Agent-led vs workflow-led orchestration

| Agent-led | Workflow-led |
|---|---|
| Flexible planning and delegation | Explicit stages and sequence |
| Useful for open-ended tasks | Useful for governed processes |
| Harder to guarantee mandatory gates | Easier to test and audit |
| More autonomy | More predictable control |

Use a hybrid design: deterministic C# controls the workflow; agents perform bounded reasoning tasks.

## 2. Define workflow states

Use these states:

~~~text
Received
RequirementAnalysed
ImpactAnalysed
AwaitingSpecificationApproval
ApprovedForImplementation
ImplementationProposed
BuildAndTestsCompleted
ReviewCompleted
AwaitingDeliveryApproval
ReadyForPullRequest
Rejected
Failed
~~~

Example: ImplementationProposed must not be reachable until a human approval is recorded. Invalid transitions must fail explicitly.

## 3. Create supporting application files

Under src/Investec.AgenticSdlc.Application/, create:

- EngineeringWorkflowState.cs
- EngineeringWorkflowInstance.cs
- EngineeringWorkflowTransition.cs
- EngineeringWorkflowStateMachine.cs
- EngineeringWorkflowService.cs
- IWorkItemProvider.cs
- LocalJsonWorkItemProvider.cs
- IRepositoryContextProvider.cs
- LocalRepositoryContextProvider.cs
- IApprovalService.cs
- ManualApprovalService.cs
- IAgentTestRunner.cs
- DotNetTestRunner.cs

Copilot prompt:

~~~text
Implement the deterministic C# engineering workflow controller in src/Investec.AgenticSdlc.Application/EngineeringWorkflowStateMachine.cs, with supporting types in EngineeringWorkflowState.cs, EngineeringWorkflowInstance.cs and EngineeringWorkflowTransition.cs.

Use explicit workflow states:
Received
RequirementAnalysed
ImpactAnalysed
AwaitingSpecificationApproval
ApprovedForImplementation
ImplementationProposed
BuildAndTestsCompleted
ReviewCompleted
AwaitingDeliveryApproval
ReadyForPullRequest
Rejected
Failed

Requirements:
1. Define a workflow instance ID and work item ID.
2. Represent current state and transition history.
3. Define allowed state transitions in one place.
4. Reject invalid transitions with a clear error.
5. Record timestamp, actor type, previous state, new state and reason for each transition.
6. Support explicit human approval and rejection decisions.
7. Do not allow an agent response to impersonate a human approval.
8. Enforce a maximum of two specification revision cycles.
9. Keep retry counts separate from specification revision counts.
10. Make state transitions deterministic and unit-testable.
11. Do not call an LLM to decide whether a transition is allowed.
12. Use an in-memory repository abstraction for this classroom version.
13. Add xUnit tests for valid and invalid transitions, approval gates and maximum revision count.
14. Build and run tests. Report exact results.
~~~

Review that state rules are centralised, transitions are auditable and actor identity distinguishes human from agent/system. Never let an agent set ApprovedForImplementation by returning text that says “approved”.

## 4. Implement the workflow service

Copilot prompt:

~~~text
Create src/Investec.AgenticSdlc.Application/EngineeringWorkflowService.cs to coordinate the existing agent abstractions and deterministic workflow controller.

First version:
1. Accept a work item ID.
2. Retrieve the work item using an IWorkItemProvider abstraction.
3. Invoke RequirementAnalysisAgent.
4. Validate the structured result.
5. Invoke ImpactAnalysisAgent with the requirement result and supplied repository context.
6. Validate the impact result.
7. Move to AwaitingSpecificationApproval.
8. Stop and return the results. Do not continue automatically.

After an explicit human approval is recorded:
9. Invoke DeveloperAgent to produce an implementation proposal or approved bounded change.
10. Run deterministic build and test commands through an explicitly configured test-runner abstraction.
11. Invoke ConventionalCodeReviewAgent.
12. Invoke AdversarialScenarioReviewer.
13. Invoke SecureDevelopmentReviewAgent.
14. Consolidate findings without discarding disagreements.
15. Move to AwaitingDeliveryApproval.

Important:
- The workflow controller, not an LLM, enforces the order.
- Agents cannot approve their own outputs.
- A missing agent result or failed tool call must stop or move the workflow to a defined failure state.
- Do not retry indefinitely.
- Do not merge, push, deploy or modify external Azure DevOps state.
- Add unit tests for sequencing, failure handling and approval gates.
- Keep the first version small and explain all files created.
~~~

## 5. Work item and repository providers

Start with local providers so the workflow is repeatable and does not depend on live ADO connectivity.

- IWorkItemProvider abstracts work-item retrieval.
- LocalJsonWorkItemProvider reads the synthetic fixture.
- IRepositoryContextProvider abstracts repository context.
- LocalRepositoryContextProvider supplies only approved source files/symbols.
- A future ADO provider can implement the same interface after identity and read permissions are verified.

If using ADO MCP, verify actual tools and identity. MCP availability does not imply permission. Use read-only work-item retrieval and do not update ADO during this lab.

## 6. Demonstrate the approval gate

Run the workflow with the synthetic work-item fixture or an approved read-only ADO provider.

Expected first phase:
1. Work item retrieved.
2. Requirement analysis completes.
3. Structured result is validated.
4. Impact analysis completes.
5. Structured result is validated.
6. State moves to AwaitingSpecificationApproval.
7. Workflow stops and returns evidence.

Review the requirement summary, acceptance criteria, unknowns, impact evidence and test impact. Only then record a human approval decision.

Ask:
- What evidence should the reviewer inspect?
- What happens if the requirement is ambiguous?
- What happens if a dependent repository is unavailable?
- Should the workflow proceed if an agent returns malformed structured output?

Expected behaviour: stop, report the gap and request clarification or repair. Do not silently proceed.

## 7. Progressive autonomy

| Level | Behaviour | Controls |
|---|---|---|
| 1 — Assistive | Agents analyse/recommend; human implements and approves transitions | Human approval at every stage |
| 2 — Supervised execution | Agent implements in approved workspace; tests run; human reviews | Scoped tools, tests and explicit approval |
| 3 — Controlled autonomy | Pre-approved low-risk steps execute automatically | Deterministic policy, state, audit and exception escalation |

Autonomy is not the number of steps completed without asking. It is the amount of work safely delegated while preserving traceability, reversibility and control.

## Checkpoint

Demonstrate that the orchestrator runs requirement and impact analysis, stops at AwaitingSpecificationApproval, rejects an invalid transition and cannot accept an agent as a human approver.
