# 02 — Spec-Driven Workflow

## Goal

Inspect how a work item becomes structured requirement and impact outputs, then demonstrate that implementation cannot proceed until a human reviews and approves them.

## What is the specification here?

The current application does not generate a separate Markdown specification file. The Requirement Analysis Agent returns a validated structured requirement; the Impact Analysis Agent returns validated impact findings. The orchestrator holds both as its preparation package and stops at <code>AwaitingSpecificationApproval</code>.

The Blazor page starts and polls workflows, but does not currently expose approval, revision or continuation buttons. Use the API routes for this exercise and explain that implementation boundary.

## Start the API

From the implementation repository:

~~~powershell
Set-Location C:\Investec\Investec-Agentic-SDLC
dotnet run --project src/Investec.AgenticSdlc.Api --urls http://localhost:5080
~~~

Open <http://localhost:5080>. The UI defaults to work item 3. Keep the process alive because preparation is stored in memory.

Use a second PowerShell terminal. The synchronous preparation route returns structured requirement and impact results:

~~~powershell
$api = "http://localhost:5080"
$body = @{ workItemId = "3" } | ConvertTo-Json
$preparation = Invoke-RestMethod -Method Post -Uri "$api/api/workflows" -ContentType "application/json" -Body $body
$preparation.workflow.currentState
$preparation.requirement
$preparation.impact
~~~

Expected state: <code>AwaitingSpecificationApproval</code>.

## Review before approval

Check that the work item ID, summary and acceptance criteria match ADO; scope and exclusions are supported; unknowns remain visible; impact findings refer to supplied repository evidence; and no agent invented policy or approval.

If requirements are materially ambiguous, do not approve just to finish the demo. Record the clarification and choose another approved training item if needed.

## Demonstrate the gate

Try continuation before approval:

~~~powershell
$workflowId = $preparation.workflow.instanceId
try { Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/continue" }
catch { "Blocked before approval: $($_.Exception.Message)" }
~~~

Expected: continuation is rejected and state remains at <code>AwaitingSpecificationApproval</code>. No developer proposal should be created.

After reviewing the findings, record the participant's decision:

~~~powershell
$decision = @{ actorId = "participant-reviewer"; reason = "Reviewed requirement and impact findings; approve bounded proposal stage." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$api/api/workflows/$workflowId/specification-approval" -ContentType "application/json" -Body $decision
~~~

This records approval; the workflow does not continue automatically. Continue explicitly in Activity 04.

## Checkpoint

Participants can explain the structured outputs, identify an unknown, show the approval transition and demonstrate that premature continuation is blocked.

## Safety and limitations

Use synthetic items only. Approval is a real workflow decision: inspect results first. Keep the API process alive between preparation, approval and continuation. Revision and rejection are not exposed in the current Blazor page or API routes; do not claim they are available in the demo UI.
