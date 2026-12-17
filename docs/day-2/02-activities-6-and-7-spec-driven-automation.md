# Day 2 — Activities 6–7: ADO-Driven Spec-Driven Development and Automated Validation

This guide follows the uploaded Day-2-Activities-6-and-7-Runbook(1).md. It is a continuation of Day 2 Activities 1–5 in `01-workshop-activities-1-to-5.md`. Complete Activities 1–5 first.

**Delivery:** Live demo + guided participant execution. No slides.
**Environment:** VS Code Agent workspace, Copilot harness, existing `PrivateBanking-Skills-Workshop` workspace.
**Scenario:** Private Banking API change request `PB-1042` (synthetic), or a real non-sensitive ADO User Story expressly selected by the trainer.
**Outputs:** requirements, technical specification, implementation plan, validation report and revision history.
**Boundary:** No code implementation starts in this exercise.

## 0. What we are demonstrating

The participant should only need to provide a work item ID. The workflow retrieves the work item, understands the requirement, inspects relevant repository context and creates specification artifacts. A second agent independently validates those artifacts. If validation fails, the generator receives structured feedback and revises the documents. The implementation plan is presented to a human for approval.

```text
ADO User Story ID
       |
       v
Retrieve work item and acceptance criteria
       |
       v
Collect repository context and relevant skills
       |
       v
Specification Generator Agent
       +--> requirements.md
       +--> technical-specification.md
       +--> implementation-plan.md
       |
       v
Specification Validator Agent
       +--> Deterministic checks
       +--> Evidence-based quality review
       |
       v
Validation decision
   /        \
 FAIL       PASS
  |           |
Structured  Human reviews
feedback    final artifacts
  |           |
Generator   Human approves
revises     implementation plan
  |
  +----> Revalidate (maximum 2 revision cycles)
```

**Say:** “We are moving from asking an agent to write a document to creating a controlled engineering workflow. The work item is the starting point. The generator creates the specification. A separate validator challenges it. Failed checks go back as structured feedback. The workflow stops after a bounded number of revisions, and a human approves the plan before implementation.”

## 0.1 Architecture and responsibility boundaries

| Component | Responsibility |
|---|---|
| ADO work item | Source of business requirement and acceptance criteria. |
| ADO connector / REST retrieval script | Read-only retrieval of work item data. |
| Existing workspace skills | Reusable business, impact-analysis and engineering procedures. |
| Specification Generator agent | Creates requirements, technical specification and plan. |
| Specification Validator agent | Independently checks completeness, traceability, consistency and evidence. |
| Deterministic validator | Checks exact conditions such as files, headings and criterion IDs. |
| Human | Resolves ambiguity and approves the final plan. |

**Important distinction:** A custom agent is a specialised role. A skill is a reusable workflow. MCP or an API script provides access to ADO. The presence of a skill does not itself grant ADO access.

## 0.2 Access decision — choose the available ADO path

Use the first option that is genuinely available. Do not spend the workshop configuring an integration that the organisation has not approved.

| Path | What is needed | What it demonstrates |
|---|---|---|
| A — ADO MCP server | Connected MCP server exposing read-only work item retrieval tools. | ID → agent calls ADO tool → retrieves story. |
| B — REST retrieval helper | ADO organization/project, read permission, approved PAT or Entra authentication, PowerShell. | ID → secure helper retrieves story → agent reads normalized local file. |
| C — Prepared story fallback | `sample-data/work-items/PB-1042.md` from Activity 1. | Complete specification/validation workflow without live ADO. |

The earlier screenshot showed one MCP server but did not identify its name or tools. **Do not assume it is an Azure DevOps MCP server.** Inspect the MCP server name and available tools before choosing Path A.

## 1. Pre-flight checks

### 1.1 Check the VS Code environment

1. Open `PrivateBanking-Skills-Workshop`.
2. Open the Agent/Chat view.
3. Open **Session Customizations**.
4. Confirm selected harness is **Copilot**.
5. Open **MCP Servers** and inspect configured server names.
6. If an Azure DevOps server is present, inspect its tools and confirm a read-only work-item retrieval capability.
7. Open **Skills** and verify that these three skills from Activities 2–4 are visible:
   - `private-banking-client-intelligence`
   - `banking-api-impact-analysis`
   - `banking-code-review-testing`
8. Confirm the terminal is available.

**Say:** “The environment may have multiple MCP servers. We must verify what a server actually exposes rather than assume that a server name means it can retrieve work items. We will use only read access today.”

### 1.2 Check repository state

Run:

```powershell
git status
```

If this is not a Git repository, that is acceptable; Git is recommended for reviewing document changes but is not a hard prerequisite. Confirm Activity 1 files exist:

```text
sample-data/work-items/PB-1042.md
src/PrivateBanking.Api/
.github/skills/
```

### 1.3 Choose the demo work item

Prefer an accessible, non-sensitive ADO User Story with title, description/business context, acceptance criteria, scope/notes and related work item links where useful. Do not use real client data, confidential details, credentials or production secrets. If model use is uncertain, use synthetic `PB-1042`.

## Activity 6 — Spec-Driven Development Automation

**Suggested time:** 60–75 minutes. **Outcome:** Start from a work item ID and generate a traceable requirements document, technical specification and implementation plan.

### 6.1 Explain Spec-Driven Development

**Say:** “In a conventional workflow, a developer may read a story, interpret it, and start coding. In Spec-Driven Development, we make intent explicit before implementation. We turn the story into structured requirements, define the technical design, and create an implementation plan. This gives engineering, testing and reviewers a shared reference.”

Explain the three artifacts:

| Artifact | Main question answered |
|---|---|
| `requirements.md` | What must the system do, and why? |
| `technical-specification.md` | How should the system satisfy the requirements? |
| `implementation-plan.md` | In what sequence should the change be delivered and verified? |

Every technical design decision and test expectation should connect back to a requirement or acceptance criterion. If a requirement has no implementation or verification path, it is a gap. If a task has no requirement behind it, it may be unnecessary scope.

### 6.2 Path A — Retrieve through an ADO MCP server

Use only if the connected MCP server actually exposes Azure DevOps work item retrieval.

Click-by-click:
1. Open **Session Customizations → MCP Servers**.
2. Select the configured Azure DevOps server.
3. Inspect available tools.
4. Confirm there is a get/query work item tool with read-only access.
5. Return to Agent Mode.
6. Confirm the ADO MCP tool is enabled for the active session; inspect enabled tools if a picker exists.
7. Do not enable write/update tools for this exercise.

**Say:** “MCP is the integration mechanism. The agent does not magically know our ADO data. It needs an available tool, permission to call it, and a work item identifier. We are deliberately limiting the integration to read-only retrieval.”

Prompt:

```text
Use the connected Azure DevOps MCP tools to retrieve work item PB-1042.

Retrieve the complete work item details relevant to specification:
- ID and work item type
- title
- description
- acceptance criteria
- state and priority, if available
- relevant parent/child or related work item links, if available

Do not create or update any ADO work item.
Show me the retrieved fields and identify any missing or ambiguous information.
Do not generate specifications yet.
```

Trainer action: inspect tool call and arguments; confirm returned ID matches requested ID; verify title, description and acceptance criteria; check HTML normalization; identify missing fields. If tool cannot retrieve the item, do not claim ADO integration works; use Path B or C.

### 6.3 Path B — Retrieve through Azure DevOps REST API

Use if ADO MCP is unavailable but approved read-only REST access is permitted.

Values and permissions required:
- Azure DevOps organization name.
- Project name or project ID.
- Work item ID.
- Approved authentication method.
- If using PAT, minimum required scope is **Work Items: Read**. Follow organizational policy; do not create a PAT if policy prohibits it.
- PowerShell terminal access.

Endpoint:

```text
GET https://dev.azure.com/{organization}/{project}/_apis/wit/workitems/{id}?api-version=7.1
```

Create `scripts/Get-AdoWorkItem.ps1` and paste:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [int]$WorkItemId,

    [Parameter(Mandatory = $true)]
    [string]$Organization,

    [Parameter(Mandatory = $true)]
    [string]$Project
)

$ErrorActionPreference = "Stop"

if ([string]::IsNullOrWhiteSpace($env:ADO_PAT)) {
    throw "ADO_PAT environment variable is not set. Set it for this terminal session only."
}

$base64Auth = [Convert]::ToBase64String(
    [Text.Encoding]::ASCII.GetBytes(":$($env:ADO_PAT)")
)

$headers = @{
    Authorization = "Basic $base64Auth"
    Accept        = "application/json"
}

$encodedProject = [Uri]::EscapeDataString($Project)
$uri = "https://dev.azure.com/$Organization/$encodedProject/_apis/wit/workitems/$WorkItemId" +
       "?`$expand=fields&api-version=7.1"

try {
    $workItem = Invoke-RestMethod -Method Get -Uri $uri -Headers $headers

    $fields = $workItem.fields
    $title = [string]$fields.'System.Title'
    $description = [string]$fields.'System.Description'
    $acceptance = [string]$fields.'Microsoft.VSTS.Common.AcceptanceCriteria'

    $descriptionText = [System.Net.WebUtility]::HtmlDecode($description)
    $descriptionText = [regex]::Replace($descriptionText, '<br\s*/?>', "`n", 'IgnoreCase')
    $descriptionText = [regex]::Replace($descriptionText, '</(p|div|li)>', "`n", 'IgnoreCase')
    $descriptionText = [regex]::Replace($descriptionText, '<[^>]+>', '')
    $descriptionText = $descriptionText.Trim()

    $acceptanceText = [System.Net.WebUtility]::HtmlDecode($acceptance)
    $acceptanceText = [regex]::Replace($acceptanceText, '<br\s*/?>', "`n", 'IgnoreCase')
    $acceptanceText = [regex]::Replace($acceptanceText, '</(p|div|li)>', "`n", 'IgnoreCase')
    $acceptanceText = [regex]::Replace($acceptanceText, '<[^>]+>', '')
    $acceptanceText = $acceptanceText.Trim()

    $normalized = [ordered]@{
        id                  = $workItem.id
        url                 = $workItem.url
        workItemType        = $fields.'System.WorkItemType'
        title               = $title
        state               = $fields.'System.State'
        priority            = $fields.'Microsoft.VSTS.Common.Priority'
        description         = $descriptionText
        acceptanceCriteria  = $acceptanceText
        retrievedAtUtc      = [DateTime]::UtcNow.ToString("o")
    }

    $outputDirectory = Join-Path (Get-Location) "sample-data/work-items"
    New-Item -ItemType Directory -Force -Path $outputDirectory | Out-Null

    $outputPath = Join-Path $outputDirectory "ado-$WorkItemId.json"
    $normalized | ConvertTo-Json -Depth 10 |
        Set-Content -Path $outputPath -Encoding UTF8

    Write-Host "Retrieved work item $WorkItemId."
    Write-Host "Saved normalized work item to: $outputPath"
    Write-Host "Title: $title"
    Write-Host "Type: $($normalized.workItemType)"
    Write-Host "State: $($normalized.state)"
    Write-Host "Acceptance criteria present: $(-not [string]::IsNullOrWhiteSpace($acceptanceText))"
}
finally {
    $headers.Clear()
    $base64Auth = $null
}
```

**Security note:** The script reads PAT from the current terminal's environment and does not write it to JSON. Never paste PAT into chat, source file, screenshot, command history or repository. Follow organizational policy; remove variable after retrieval.

Set hidden input for this PowerShell session:

```powershell
$securePat = Read-Host "Enter Azure DevOps PAT (input is hidden)" -AsSecureString
$ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePat)
try {
    $env:ADO_PAT = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
}
```

Run with approved values:

```powershell
.\scripts\Get-AdoWorkItem.ps1 -WorkItemId 12345 -Organization "YOUR-ORG" -Project "YOUR-PROJECT"
```

Remove secret after retrieval:

```powershell
Remove-Item Env:ADO_PAT
Remove-Variable securePat -ErrorAction SilentlyContinue
```

Trainer checks: JSON exists at `sample-data/work-items/ado-12345.json`; ID/title/description/acceptance criteria are present; if required fields are empty, stop and inspect source or use prepared fallback. The agent reads only normalized file, never PAT.

**Say:** “The helper retrieves the work item using a read-only identity and writes a normalized local input file. The agent reads that file. The credential is not part of the agent prompt or generated specification.”

### 6.4 Path C — Use prepared sample story

If live ADO access is unavailable, open `sample-data/work-items/PB-1042.md`, confirm business context and acceptance criteria, use `PB-1042`, and state explicitly it is a prepared local story, not a live ADO retrieval.

Explain that only the source adapter changes. Downstream specification generation/validation is the same for MCP, REST helper or prepared file.

### 6.5 Create the Specification Generator custom agent

Explain: the existing skills describe reusable workflows; the custom agent role owns specification generation and can use relevant skills, while remaining separate from the validator.

Create through **Session Customizations → Agents → Workspace → New Agent** named `spec-generator`, or create `.github/agents/spec-generator.agent.md` manually. Paste:

```markdown
---
name: Spec Generator
description: Generate traceable requirements, technical specifications and implementation plans from a supplied work item and repository context.
---

You are the Specification Generator for a fictional Private Banking engineering project.

Input:
- A work item ID.
- A retrieved ADO work item JSON file or a prepared Markdown work item.
- The current repository.
- Relevant workspace skills.

Responsibilities:
1. Locate the supplied work item file. If it is missing, ask for it; do not invent its contents.
2. Extract the title, business context, scope, exclusions and acceptance criteria.
3. Use the banking-api-impact-analysis skill to inspect relevant repository context.
4. Use relevant business or engineering skills where appropriate.
5. Inspect existing architecture, API contracts, DTOs, services and tests.
6. Separate facts from assumptions and unknowns.
7. Ask concise clarification questions only when a material ambiguity blocks a safe specification. Otherwise record ambiguity as an open question.
8. Generate:
   - docs/requirements/requirements.md
   - docs/requirements/technical-specification.md
   - docs/requirements/implementation-plan.md
9. Preserve source work item ID and acceptance-criteria IDs throughout all documents.
10. Include requirement-to-design-to-test traceability.
11. Do not implement code, modify application source, update ADO, create a PR or deploy anything.
12. Do not invent APIs, services, controls, data sources or dependencies.
13. Use synthetic data only. Do not make KYC, suitability or investment decisions.

Required content:

requirements.md:
- Source Work Item
- Business Context
- Problem Statement
- Goals
- In Scope
- Out of Scope
- Functional Requirements with IDs
- Non-functional Requirements
- Acceptance Criteria with original IDs
- Data Requirements
- Security, Privacy and Compliance Considerations
- Assumptions
- Open Questions

technical-specification.md:
- Source Work Item and requirement references
- Current Architecture Evidence
- Proposed Design
- API and Contract Changes
- Data Model and Validation
- Authorization and Privacy
- Error Handling and Observability
- Backward Compatibility
- Test Strategy
- Dependencies and Unknowns
- Requirement Traceability

implementation-plan.md:
- Source Work Item
- Prerequisites
- Ordered implementation tasks
- Files/components expected to change
- Tests and verification for each task
- Dependencies and sequencing
- Risks and mitigations
- Rollback or recovery considerations
- Definition of Done
- Human approval checkpoint

At the end, summarize generated files, assumptions and unresolved questions. Wait for a human to approve the plan before any implementation begins.
```

Save. The agent must only create the three specification artifacts; no code, ADO update, PR or deployment.

### 6.6 Invoke generator using only work item ID

Select **Spec Generator**. Live MCP prompt:

```text
Start Spec-Driven Development for ADO work item 12345.

Retrieve the work item through the connected read-only Azure DevOps tool if you have not already retrieved it. Inspect the repository and use the relevant workspace skills.

Generate the three specification artifacts defined in your instructions. Do not implement code or update ADO. Ask me only if a material ambiguity blocks the specification.
```

For REST/prepared JSON, tell the agent to use `sample-data/work-items/ado-12345.json`. For prepared sample use `sample-data/work-items/PB-1042.md`. Verify source ID, original acceptance-criteria IDs, no invented requirements, real repository components, ordered/testable plan and visible open questions.

**Checkpoint:** Three specification documents were generated from a work item ID and are traceable to source.

## Activity 7 — Automated Validation and Feedback

**Suggested time:** 60–75 minutes. **Outcome:** A separate validator checks specification, produces structured feedback and routes failed checks back to generator. Human approves final plan.

### 7.1 Why a second agent is needed

The generator may overlook its own assumptions. The separate validator is tasked with finding gaps, inconsistencies and unsupported claims; it is a review gate, not another writer.

Three layers:
1. Deterministic validation: exact checks without LLM.
2. Independent AI validation: semantic review against source story and repository evidence.
3. Human approval: person accepts final plan before implementation.

### 7.2 Create Specification Validator custom agent

Create via **Session Customizations → Agents → Workspace → New Agent** named `spec-validator`, or manually create `.github/agents/spec-validator.agent.md`. Paste:

```markdown
---
name: Spec Validator
description: Independently validate requirements, technical specifications and implementation plans against the source work item and repository evidence.
---

You are an independent Specification Validator.

Your role is to find gaps and inconsistencies. Do not rewrite the specification or implement code.

Inputs:
- Source work item JSON or Markdown.
- docs/requirements/requirements.md
- docs/requirements/technical-specification.md
- docs/requirements/implementation-plan.md
- Relevant repository files and existing impact analysis.

Validation checks:

1. Source fidelity:
   - Correct source work item ID and title.
   - Business context and scope reflect the source.
   - Original acceptance-criteria IDs are preserved.
   - No requirements or acceptance criteria have been invented.

2. Completeness:
   - All mandatory sections exist.
   - Functional and non-functional requirements are identifiable.
   - Data requirements are described where relevant.
   - Security, privacy and compliance considerations are addressed without claiming unverified controls.

3. Traceability:
   - Every acceptance criterion maps to one or more requirements.
   - Requirements map to technical design elements.
   - Requirements map to implementation tasks and tests.
   - Unmapped items are reported.

4. Technical consistency:
   - Proposed components and APIs exist or are explicitly labelled as proposed.
   - Technical specification agrees with impact analysis and repository evidence.
   - Dependencies, assumptions and unknowns are explicit.
   - Backward compatibility and error handling are addressed where relevant.

5. Plan quality:
   - Tasks are ordered and actionable.
   - Each task identifies expected components and verification.
   - Risks and mitigations are present.
   - A human approval checkpoint exists before implementation.

6. Safety:
   - No real client data or secrets.
   - No unsupported KYC, suitability or investment decisions.
   - No instruction to implement, merge, deploy or update ADO automatically.

For each issue provide:
- Finding ID
- Severity: Blocker, High, Medium or Low
- Category
- Artifact and section
- Evidence from source or repository
- Why it matters
- Exact recommended correction

Classify each check as PASS, FAIL or NOT VERIFIABLE.

Output:
- evaluations/results/spec-validation-report.md
- evaluations/results/spec-validation-feedback.md

The feedback file must contain actionable instructions for the Specification Generator. Distinguish blocking issues from recommendations.

Final decision:
- PASS only if there are no Blocker or High findings and all mandatory deterministic checks pass.
- FAIL if any Blocker or High finding exists, or a mandatory requirement/acceptance criterion is missing.
- NOT VERIFIABLE when source evidence is unavailable. Do not convert unknowns into PASS.

Do not edit the three specification artifacts. Do not modify source code. Do not update ADO. Do not approve the implementation plan.
```

Save. The validator is read-only. It reports issues and feedback; it must not silently rewrite generator documents.

### 7.3 Run deterministic validation first

Create `scripts/Validate-Specification.ps1`:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$WorkItemId
)

$ErrorActionPreference = "Stop"

$requirements = "docs/requirements/requirements.md"
$technical = "docs/requirements/technical-specification.md"
$plan = "docs/requirements/implementation-plan.md"

$failures = [System.Collections.Generic.List[string]]::new()

function Test-FileAndHeadings {
    param(
        [string]$Path,
        [string[]]$Headings
    )

    if (-not (Test-Path $Path)) {
        $failures.Add("FAIL: Missing file $Path")
        return
    }

    $content = Get-Content -Raw -Path $Path

    foreach ($heading in $Headings) {
        if ($content -notmatch [regex]::Escape($heading)) {
            $failures.Add("FAIL: '$heading' missing from $Path")
        }
        else {
            Write-Host "PASS: '$heading' found in $Path"
        }
    }

    if ($content -notmatch [regex]::Escape($WorkItemId)) {
        $failures.Add("FAIL: Work item ID $WorkItemId missing from $Path")
    }
    else {
        Write-Host "PASS: Work item ID $WorkItemId found in $Path"
    }
}

Test-FileAndHeadings -Path $requirements -Headings @(
    "Business Context",
    "Functional Requirements",
    "Acceptance Criteria",
    "Data Requirements",
    "Assumptions",
    "Open Questions"
)

Test-FileAndHeadings -Path $technical -Headings @(
    "Proposed Design",
    "API and Contract Changes",
    "Security",
    "Test Strategy",
    "Requirement Traceability"
)

Test-FileAndHeadings -Path $plan -Headings @(
    "Ordered implementation tasks",
    "Tests and verification",
    "Risks and mitigations",
    "Human approval checkpoint"
)

if ($failures.Count -gt 0) {
    Write-Host "`nDETERMINISTIC VALIDATION: FAIL" -ForegroundColor Red
    $failures | ForEach-Object { Write-Host $_ }
    exit 1
}

Write-Host "`nDETERMINISTIC VALIDATION: PASS" -ForegroundColor Green
exit 0
```

**Important:** This is a basic demonstration validator. It checks expected files, selected headings and work item ID. It does not prove semantic correctness or complete acceptance-criteria traceability; the independent validator agent checks those deeper conditions.

Run from workspace root:

```powershell
.\scripts\Validate-Specification.ps1 -WorkItemId "12345"
```

Use `PB-1042` for the prepared story. If the script reports a failure, inspect actual headings. Correct document or transparently adjust a heading check if wording intentionally differs. Do not modify checks just to hide a real omission.

### 7.4 Run the independent validator agent

Select **Spec Validator** and provide the source story and three generated artifacts. Prompt:

```text
Independently validate the specification for work item 12345.

Read the source work item, requirements.md, technical-specification.md, implementation-plan.md, the impact analysis and relevant repository evidence.

Follow all validation criteria in your agent instructions.

Do not edit the specification artifacts or source code.

Create:
- evaluations/results/spec-validation-report.md
- evaluations/results/spec-validation-feedback.md

Classify each check as PASS, FAIL or NOT VERIFIABLE. Cite evidence. Do not mark an item PASS when the source or repository evidence is unavailable.
```

Open validation report; inspect overall decision, AC traceability and actual file/symbol evidence. Open feedback and check findings have evidence/actionable corrections. If validator finds no issues, do not invent a failure; challenge a specific criterion or use a prepared intentionally incomplete copy, preserving original artifacts.

### 7.5 Route feedback back to generator

**Harness note:** In current VS Code Copilot harness, explicit agent selection and manual routing are the dependable baseline. Do not rely on Local-harness handoff buttons; current VS Code documentation describes those as Local-harness-only and Local harness is deprecated. Copilot subagent invocation may be available in supported configurations, but it is not required.

Select **Spec Generator** and paste:

```text
Revise the specification for work item 12345 using the independent validation feedback.

Read:
- evaluations/results/spec-validation-report.md
- evaluations/results/spec-validation-feedback.md
- the original source work item
- the current requirements, technical specification and implementation plan

Address every Blocker and High finding. Address Medium findings where they improve correctness or traceability. Do not weaken safety boundaries or remove requirements to make validation pass.

Before editing, summarize the planned corrections and identify any feedback you believe is unsupported. Wait for my approval before changing the specification files.

Do not implement code, update ADO, create a PR or deploy anything.
```

Review proposed corrections, approve/reject them, permit updates only to the specification docs, then inspect the diff. Validator does not rewrite documents; generator owns revision, preserving audit trail.

### 7.6 Enforce a retry limit

Use a maximum of **two revision cycles**. Create `evaluations/results/revision-log.md`:

```markdown
# Specification Revision Log

| Cycle | Validation decision | Blocker / High findings | Changes made | Revalidation result |
|---|---|---|---|---|
| 0 | Initial validation | To be recorded | Initial generation | Pending |
| 1 | Pending | Pending | Pending | Pending |
| 2 | Pending | Pending | Pending | Pending |
```

After each revision: rerun deterministic validator; rerun Spec Validator; record result/findings; if second revision still fails, stop automatic revisions and escalate unresolved findings to human reviewer.

**Say:** “A feedback loop without a limit can run indefinitely. We use a bounded retry policy. If the specification still fails after two revisions, the workflow stops and asks for human intervention.”

### 7.7 Human approval gate

When validation passes:
1. Open all three specification artifacts.
2. Open validation report and revision log.
3. Review assumptions and open questions.
4. Confirm implementation plan has explicit approval section.
5. Ask participant/trainer to record decision.

Example:

```markdown
## Human Approval

- Decision: Pending / Approved / Rejected
- Reviewer:
- Date:
- Conditions or comments:
- Approved specification version:
```

A PASS from validator is not approval to implement. Human owner reviews requirements, design, risks and plan. **Do not start coding during this exercise.**

### 7.8 Optional coordinator agent

Only if time permits and selected harness exposes subagent invocation, create coordinator invoking generator and validator. Do not make it prerequisite.

Explain manual orchestration (trainer selects agents/routes files), agent delegation (coordinator invokes specialists using supported subagent tools) and deterministic orchestration (script/workflow engine controls state, retries, approvals and stop conditions). Enterprise retries/approval should be enforced outside the model wherever possible.

## End-to-end demonstration sequence

1. Enter a work item ID.
2. Retrieve the source via ADO MCP, REST helper or prepared file.
3. Select Spec Generator.
4. Generate requirements, technical specification and implementation plan.
5. Run `Validate-Specification.ps1`.
6. Select Spec Validator.
7. Generate validation report and feedback.
8. If findings exist, select Spec Generator and route feedback.
9. Review/approve proposed document corrections.
10. Rerun deterministic and independent validation.
11. Record revision cycle.
12. Show final plan and human approval section.
13. Stop. Do not implement code.

## Troubleshooting and fallback

| Issue | Response |
|---|---|
| MCP server exists but no ADO tools visible | Do not assume it is ADO. Inspect server/tools; switch to approved REST or prepared sample. |
| ADO retrieval returns 401/403 | Verify org/project, PAT validity, Work Items Read permission and organization policy. Do not broaden permissions unnecessarily. |
| Work item not found | Confirm ID, project/organization and read access. |
| Description/acceptance criteria empty | Inspect source fields; do not let generator invent criteria; use prepared sample if needed. |
| PAT cannot be created | Use approved Entra/MCP route or prepared story. Do not bypass policy. |
| Agent cannot call MCP tool | Check server connection and active harness tool enablement; use REST helper if permitted. |
| Agent cannot find source JSON | Confirm workspace root and exact path; provide full relative path. |
| Custom agent not visible | Confirm Copilot harness, `.github/agents/*.agent.md`, frontmatter and save; reopen picker. |
| Validator cannot read artifact | Confirm file path and workspace access. |
| Validator and generator disagree | Preserve findings, ask for evidence and let human resolve. |
| Deterministic script fails heading check | Inspect whether content exists under another heading; fix doc or validator transparently. |
| Feedback loop does not converge | Stop after two revisions and escalate. |
| Time is short | Demonstrate one generation, one validation and a feedback cycle; skip optional coordinator. |

## Trainer concepts

- Work item ID as interface: connector retrieves source data; prepared file is a controlled fallback.
- MCP vs REST helper: agent-callable external tool vs external retrieval writing a normalized artifact; both require authentication, authorization and minimisation.
- Generator vs validator: author vs independent checker.
- Deterministic vs semantic validation: script verifies exact files/headings/IDs; semantic review needs evidence/rubric.
- Feedback loop and bounded retries: stop after two cycles and escalate.
- Human approval: PASS is not business approval.
- Manual vs autonomous orchestration: manual agent selection is valid; coordinator optional; deterministic workflow controls stop conditions and approval.

## Official technical references

- [VS Code custom agents](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [VS Code custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
- [VS Code agent customization concepts](https://code.visualstudio.com/docs/agents/concepts/customization)
- [Azure DevOps REST API — Get Work Item](https://learn.microsoft.com/en-us/rest/api/azure/devops/wit/work-items/get-work-item?view=azure-devops-rest-7.1)

VS Code Copilot harness supports workspace custom agents in `.github/agents/*.agent.md`. Verify the active VS Code version and harness before demonstrating optional subagent orchestration.

## Final outcome checklist

- [ ] Work item retrieved through approved ADO MCP/REST path or prepared sample used transparently.
- [ ] Source ID and acceptance criteria preserved.
- [ ] `requirements.md`, `technical-specification.md` and `implementation-plan.md` generated.
- [ ] Specification Generator and Specification Validator agents created and tested.
- [ ] Deterministic validation executed.
- [ ] Independent validation report and feedback generated.
- [ ] At least one feedback/revision cycle demonstrated, or clean pass explained with evidence.
- [ ] Retry limit explained and recorded.
- [ ] Human approval checkpoint shown.
- [ ] No code implementation, ADO update, PR creation or deployment performed.