# 04 — End-to-End Workflow Validation

## Purpose

This activity validates how the pieces work together, not just whether each agent can answer a prompt. Participants follow one synthetic ADO work item through retrieval, requirement and impact analysis, two approval gates, a proposed change, local checks and three independent reviews.

The activity also makes limitations visible. A workflow can reach a final state without performing a PR action, and the local test runner can test the checkout without testing the un-applied proposal. Accurate reporting is part of validation.

## Learning objectives

You will be able to:

- Trace the same workflow ID across API requests.
- Verify handoffs and structured outputs.
- Demonstrate that a human decision is required before each major stage.
- Inspect failure states and state transitions.
- Explain what the build/test result actually validates.
- Distinguish workflow readiness from creating or merging a PR.

## Workflow being validated

~~~text
ADO item
 -> Requirement Analysis
 -> requirement schema validation
 -> bounded repository context
 -> Impact Analysis
 -> impact schema validation
 -> AwaitingSpecificationApproval
 -> human approval
 -> Developer proposal
 -> configured local build and tests
 -> Code Review
 -> Adversarial Review
 -> Security Review
 -> AwaitingDeliveryApproval
 -> human approval
 -> ReadyForPullRequest
~~~

The orchestrator stops when a required result is missing, invalid or unsuccessful. The workflow is held in memory, so keep the same API process running from preparation to final approval.

## Preflight

1. Complete Architecture, Spec-driven workflow and Requirement agent evaluation activities.
2. Check that the current workspace is <code>C:\Investec\Investec-Agentic-SDLC</code>.
3. Start the API as documented in Activity 02 and confirm the page opens at <http://localhost:5080>.
4. Confirm work item 3 exists in the training ADO project. Choose another approved synthetic item if needed.
5. Allow sufficient time for Foundry model calls, local build and tests.
6. Keep credentials and device-code windows off the projector.

## Phase A — prepare the workflow

Use a second PowerShell terminal:

~~~powershell
$api = "http://localhost:5080"
$body = @{ workItemId = "3" } | ConvertTo-Json
$preparation = Invoke-RestMethod -Method Post -Uri "$api/api/workflows" -ContentType "application/json" -Body $body
$workflowId = $preparation.workflow.instanceId

"Workflow ID: $workflowId"
"State: $($preparation.workflow.currentState)"
$preparation.workItem
$preparation.requirement | ConvertTo-Json -Depth 12
$preparation.impact | ConvertTo-Json -Depth 12
~~~

The response should identify the requested work item and contain the validated requirement and impact objects. The state should be <code>AwaitingSpecificationApproval</code>.

Before proceeding, ask the group to find:
- One acceptance criterion that must be preserved.
- One unknown that needs a human answer.
- One impact claim and the repository evidence supporting it.
- One test or risk that should be considered before implementation.

If the item or outputs are wrong, stop. Do not use a successful HTTP response as proof of a correct analysis.

## Phase B — test the specification gate

The API should reject continuation before specification approval:

~~~powershell
try {
  Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/continue"
} catch {
  "Expected rejection before approval: $($_.Exception.Message)"
}

$status = Invoke-RestMethod -Method Get -Uri "$api/api/workflows/$workflowId"
$status.currentState
$status.transitionHistory | ConvertTo-Json -Depth 8
~~~

Expected: continuation is rejected; the current state remains <code>AwaitingSpecificationApproval</code>; the Developer Agent has not run.

After participants review the analysis, record an explicit human decision:

~~~powershell
$specDecision = @{ actorId = "participant-reviewer"; reason = "Reviewed requirement, unknowns and impact evidence; approve bounded proposal stage." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/specification-approval" -ContentType "application/json" -Body $specDecision
~~~

Do not approve merely to make the demo advance. If the requirement is materially ambiguous, discuss what clarification is needed and use a different approved item for the live run.

## Phase C — proposal, local checks and three reviews

Continue explicitly:

~~~powershell
$completion = Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/continue"
$completion.workflow.currentState
$completion.implementationProposal | ConvertTo-Json -Depth 14
$completion.testRun | ConvertTo-Json -Depth 10
$completion.reviews | ConvertTo-Json -Depth 14
~~~

The expected state is <code>AwaitingDeliveryApproval</code>. Review each returned report:

- **Developer proposal:** Are file paths within the approved workspace? Are changes linked to accepted requirements? Are restrictions, assumptions and limitations stated?
- **Test run:** Which commands ran? What was their exit status? What does the output claim to have checked?
- **Conventional code review:** Are findings evidence-based and tied to the proposed diff?
- **Adversarial review:** Does it challenge failure, concurrency and misuse cases without presenting hypotheticals as observed facts?
- **Security review:** Does it identify relevant trust boundaries and avoid unsupported compliance claims?

The workflow returns distinct review reports; compare them rather than collapsing disagreements into “the agents approved it.”

### Critical test interpretation

In the current implementation, the test runner executes configured <code>dotnet build</code> and unit-test commands against the current checkout. The Developer Agent's proposed patch is not applied first. Therefore:

- A passing test run establishes that the current workspace commands passed.
- It does not establish that the proposed diff compiles or that tests cover the proposal.
- Report proposal review and workspace test results as two separate evidence items.

## Phase D — test the delivery gate

Before approval, try to record whether reviewers have enough evidence. Inspect the proposed changes, test output and all three reports. Then record the decision:

~~~powershell
$deliveryDecision = @{ actorId = "participant-reviewer"; reason = "Reviewed the proposal, current-workspace test results, and all three review reports." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/delivery-approval" -ContentType "application/json" -Body $deliveryDecision

$final = Invoke-RestMethod -Method Get -Uri "$api/api/workflows/$workflowId"
$final.currentState
$final.transitionHistory | ConvertTo-Json -Depth 8
~~~

Expected state: <code>ReadyForPullRequest</code>. This is an internal state only. No PR is created, pushed, merged or deployed.

## Controlled failure cases

Use safe checks that do not damage the repository:

| Case | How to check | Expected observation |
|---|---|---|
| Unknown item ID | Start with an ID known not to exist in the training project. | Retrieval fails; requirement and later agents do not run. |
| Continue without approval | Use the route before recording specification approval. | Request is rejected; Developer Agent is not invoked. |
| Configured tests fail | Review the existing unit-test failure fixture rather than breaking the real checkout. | Workflow stops before reviews and moves to failure. |
| Invalid agent structure | Use recorded validation tests or captured sanitized failure output. | Invalid data is rejected; it is not passed to the next stage. |
| API restart | Restart only after ending the current exercise. | The in-memory preparation is gone; a fresh workflow must be started. |

Do not deliberately interrupt credentials or Foundry during a participant run unless the facilitator has planned a controlled failure demonstration.

## Evidence sheet

Record one row per transition:

| Step | Expected state/output | Observed evidence | Pass/fail | Notes |
|---|---|---|---|---|
| ADO retrieval | Correct work-item ID and content | | | |
| Requirement analysis | Valid structured result | | | |
| Impact analysis | Evidence-linked report | | | |
| Specification gate | Awaiting human decision | | | |
| Developer proposal | Bounded proposed files | | | |
| Local build/tests | Commands and exit status | | | |
| Three reviews | Separate validated reports | | | |
| Delivery gate | Awaiting human decision | | | |
| Final state | ReadyForPullRequest | | | |

## Completion criteria

The group has inspected both approval gates, traced the same workflow ID, reviewed all structured outputs and reports, recorded test evidence accurately, and avoided claiming that a patch was applied or a PR created.
