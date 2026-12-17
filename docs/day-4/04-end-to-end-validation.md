# 04 — End-to-End Workflow Validation

## Goal

Exercise the real local workflow from ADO retrieval through both human decision gates. Verify handoffs, structured outputs, failure behavior and the limits of the current demo.

## Before you start

1. Complete Activities 01–03.
2. Confirm the API is running at <http://localhost:5080>.
3. Choose an approved synthetic training item. Work item 3 is the default example.
4. Keep the same API process alive through delivery approval; preparation is in memory.
5. Allow time for configured local build and unit-test commands.

## Happy path

### 1. Fetch and prepare

In a second PowerShell terminal:

~~~powershell
$api = "http://localhost:5080"
$body = @{ workItemId = "3" } | ConvertTo-Json
$preparation = Invoke-RestMethod -Method Post -Uri "$api/api/workflows" -ContentType "application/json" -Body $body
$workflowId = $preparation.workflow.instanceId
$preparation.workflow.currentState
$preparation.requirement
$preparation.impact
~~~

Confirm the work item was retrieved, Requirement Analysis and Impact Analysis returned validated structured outputs, and the workflow reached <code>AwaitingSpecificationApproval</code>.

### 2. Verify the first gate

Trying <code>/continue</code> before approval should fail. Review the results before recording human approval:

~~~powershell
$decision = @{ actorId = "participant-reviewer"; reason = "Reviewed requirement and impact findings; approve bounded proposal stage." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/specification-approval" -ContentType "application/json" -Body $decision
~~~

### 3. Continue through proposal, checks and reviews

~~~powershell
$completion = Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/continue"
$completion.workflow.currentState
$completion.implementationProposal
$completion.testRun
$completion.reviews
~~~

Expected state: <code>AwaitingDeliveryApproval</code>. Inspect each code, adversarial and security review report. Confirm the test runner reports configured commands and outcomes.

### 4. Verify the delivery gate

Do not approve until the proposal, checks and reviews have been inspected. Record the human decision:

~~~powershell
$deliveryDecision = @{ actorId = "participant-reviewer"; reason = "Reviewed build/test evidence and all three review reports." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/delivery-approval" -ContentType "application/json" -Body $deliveryDecision
Invoke-RestMethod -Method Get -Uri "$api/api/workflows/$workflowId"
~~~

Expected final state: <code>ReadyForPullRequest</code>. It does not create a PR; this demo stops at workflow readiness.

## Controlled failure checks

Use these checks without damaging the workspace:
- **Invalid work item ID:** confirm retrieval errors surface and later agents do not run.
- **Continue before specification approval:** verify the gate blocks continuation.
- **Configured test failure:** use the existing unit-test fixture for this failure path; do not break the workshop workspace to force an error.
- **Malformed agent response or unavailable Foundry:** capture the sanitized error and workflow state. Do not report a successful run if schema validation failed.
- **API restart mid-workflow:** in-memory preparation cannot continue after restart; start a fresh workflow.

## Handoff evidence checklist

- [ ] Work item ID and source fields match the training item.
- [ ] Requirement preserves criteria and marks unknowns.
- [ ] Impact output refers to supplied source context.
- [ ] State pauses at specification approval.
- [ ] Continuation is blocked before approval.
- [ ] Reviewer identity and reason are recorded.
- [ ] Developer proposal is bounded to approved paths.
- [ ] Build/tests and three independent review reports are returned.
- [ ] State pauses at delivery approval.
- [ ] Final human decision is recorded.
- [ ] No claim is made that the proposal was applied or a PR created.

## Important implementation boundary

The test runner runs configured <code>dotnet build</code> and unit-test commands against the current workspace. It does not apply the developer's proposed patch before those checks. Report accurately: the workspace checks passed or failed, and the proposal was separately reviewed. The Blazor UI starts and polls; use API routes for full approval-and-continuation validation.
