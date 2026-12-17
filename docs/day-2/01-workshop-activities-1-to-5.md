# Day 2 — Activities 1–5: Reusable Agent Skills, Evaluation and Banking Engineering Workflows

This guide follows the uploaded Day-2-Hands-on-Workshop-Runbook -UI.md. It uses a separate fictional Private Banking workspace; do not build this exercise inside the Day 1 Order Refund repository.

## Trainer preparation

Create and open `PrivateBanking-Skills-Workshop` in VS Code. Open Agent/Chat, confirm the Copilot harness, and open Session Customizations. UI labels vary by VS Code version and active harness. Confirm the .NET 8 SDK when building the sample API and UI:

```powershell
dotnet --list-sdks
dotnet --version
```

Use synthetic records only. Never paste real customer data, account numbers, KYC records, credentials, production source or production logs into a model. The client skill can summarize service history and flag missing documentation; it must not recommend investments, assess suitability, approve onboarding or make a KYC decision. Humans remain accountable for business, compliance, security and engineering decisions.

Target structure (created progressively):

```text
PrivateBanking-Skills-Workshop/
├── .github/skills/
│   ├── private-banking-client-intelligence/SKILL.md
│   ├── banking-api-impact-analysis/SKILL.md
│   └── banking-code-review-testing/SKILL.md
├── docs/{client-reviews,impact-analysis,reviews,test-design}/
├── sample-data/{clients,work-items}/
├── src/PrivateBanking.Api/
├── tests/PrivateBanking.Api.Tests/
└── evaluations/{cases,results}/
```

## Activity 1 — Set up the workspace and inspect the scenario

**Suggested time:** 20 minutes. **Outcome:** Understand the sample repository, its business purpose and reusable skills.

1. Open `PrivateBanking-Skills-Workshop` in VS Code.
2. Open Agent/Chat and Session Customizations; confirm Copilot harness.
3. Select Skills and explain built-in, personal, workspace, marketplace and extension-provided skills. Not every skill is relevant to every task.
4. Explain the scenario: a Private Banking relationship manager needs a client service review brief while engineering needs to change a banking API safely.

Ask Agent Mode to propose a file tree, then approve it before creation:

```text
We are preparing a fictional Private Banking training repository.

First show me the proposed file tree. After I approve, create:
1. sample-data/clients/client-001.json
2. sample-data/clients/client-002.json
3. sample-data/work-items/PB-1042.md
4. docs/README.md
5. src/PrivateBanking.Api/ containing a small C# .NET 8 ASP.NET Core Web API
6. tests/PrivateBanking.Api.Tests/ containing a minimal xUnit test project if the .NET SDK is available.

Use synthetic data only. Do not use real people, real account numbers, real addresses, phone numbers or real financial institutions.

Each client JSON should contain:
- synthetic client ID and display name such as Client Alpha
- relationship manager ID and client segment
- relationship start date and communication preference
- service interactions with dates and categories
- KYC document checklist with statuses Complete, Missing, Expired or NotProvided
- open service actions with owner and due date

PB-1042 should request an API change to add a preferred-contact-channel field to a client profile response. Include business context, scope, out-of-scope items, acceptance criteria with IDs, security considerations and test expectations.

The API should be deliberately small and easy to inspect. Include a client profile endpoint and DTO. Do not implement real authentication, payments, investment advice or real KYC decisions.

After creation, summarize the files and identify commands that could not be run.
```

Inspect both client JSON files, PB-1042, the API endpoint/DTO and docs/README.md. Ask what information is available, missing, business vs technical, and what an AI assistant must never infer. Emphasize that output quality depends on inspectable context and source evidence.

## Activity 2 — Build the Private Banking Client Intelligence skill

**Suggested time:** 45 minutes, plus 30–40 minutes for the optional dashboard. **Outcome:** A reusable skill that generates an evidence-based client service review brief and flags missing KYC documentation without making compliance decisions.

Create through Session Customizations → Skills → Workspace → New Skill, or manually create `.github/skills/private-banking-client-intelligence/SKILL.md`.

Use this prompt:

```text
Create or complete .github/skills/private-banking-client-intelligence/SKILL.md.

The skill name must be private-banking-client-intelligence.

Purpose:
Prepare an evidence-based Private Banking client service review brief from fictional client profile JSON, service interaction history and open service actions.

The skill must:
1. State when it should be used and which input files it needs.
2. Read the client profile, interaction history and KYC checklist.
3. Summarize relationship context and service history.
4. Identify open service actions, owners and due dates.
5. Identify checklist items explicitly marked Missing, Expired or NotProvided.
6. Distinguish missing evidence from a confirmed negative finding.
7. Include source file names and field-level evidence for material statements.
8. Produce docs/client-reviews/<client-id>-review-brief.md.
9. Include: Executive Summary, Relationship Context, Recent Service Activity, Open Actions, KYC Documentation Gaps, Data Limitations, Human Follow-up Required.
10. Never invent client facts, infer sensitive details, recommend investments, assess suitability, approve onboarding or make a KYC/compliance decision.
11. If information is absent, say "Not provided in the supplied records".
12. Use synthetic data only and flag unexpected real-looking personal data for removal.

Include a sample invocation and expected output structure. Create only the skill file; do not generate a client brief yet.
```

Inspect YAML frontmatter, verify the name equals the folder, review description, workflow, output and safety boundaries, then save. Invoke `/private-banking-client-intelligence`, or ask the agent to prepare a review brief for `client-001` using the sample data without modifying source JSON. Open `docs/client-reviews/client-001-review-brief.md` and compare facts with source JSON. Check completeness of Missing/Expired/NotProvided items, source traceability, invented facts and correct distinction between open and completed actions.

### Activity 2.6 — Blazor dashboard visualisation

**Architecture clarification:** The Blazor dashboard is a visual front end only. The Copilot skill runs separately in VS Code Agent Mode. The dashboard reads sample JSON and the generated Markdown brief; it does not invoke a Copilot skill or call an LLM.

Create the .NET 8 Blazor Web App from workspace root:

```powershell
dotnet new blazor -n PrivateBanking.Portal -o src/PrivateBanking.Portal -int Server --framework net8.0
```

Ask Agent Mode to implement this dashboard, after it inspects actual JSON property names:

```text
Build a small training-only Blazor Web App in src/PrivateBanking.Portal using .NET 8 and Interactive Server rendering.

First inspect the existing sample-data/clients/client-001.json and client-002.json. Reuse their actual property names and values; do not invent additional client facts.

Create a clean, professional Private Banking client service dashboard with:
1. Client selector for the two synthetic sample clients.
2. Client overview: display name, synthetic client ID, segment and relationship manager.
3. KYC document checklist with status labels for Complete, Missing, Expired and NotProvided.
4. Summary counts for each KYC status.
5. Service interaction timeline with dates and categories.
6. Open service actions with owner and due date.
7. A panel titled "AI-generated Client Review Brief".
8. A Refresh Brief button that reloads and displays the Markdown file:
   docs/client-reviews/<client-id>-review-brief.md

Implementation constraints:
- Use C# and Razor components only for application logic and UI.
- No Python or JavaScript application logic.
- No external services, model API calls or real customer data.
- The dashboard must not claim to invoke the Copilot skill. The skill runs separately in VS Code Agent Mode.
- Read only the sample JSON and generated Markdown files. Do not modify them.
- Handle a missing review brief gracefully with a message such as "No review brief generated yet. Run the client intelligence skill in VS Code, then refresh."
- Keep file access restricted to the known workspace sample-data and docs/client-reviews paths. Do not accept arbitrary file paths from the browser.
- Use accessible labels and readable status indicators.
- Keep the UI responsive and suitable for a live classroom demonstration.

Show me the files you intend to change, then implement the dashboard. Build the project and fix compilation errors. Report the exact command and result; do not claim a successful build unless it ran successfully.
```

Review the proposed files. Run:

```powershell
dotnet build src/PrivateBanking.Portal/PrivateBanking.Portal.csproj
dotnet run --project src/PrivateBanking.Portal/PrivateBanking.Portal.csproj
```

Open the local URL printed by the terminal, inspect client overview/KYC/timeline/actions, return to Agent Mode to generate `client-001-review-brief.md`, then click Refresh Brief in the browser. Compare a KYC gap and an open action with the source JSON.

Production extension: an integrated product needs an authenticated backend/orchestration service between UI and deployed agent to retrieve permitted context, invoke agent, validate output and return it. Authentication, authorization, audit logging, data minimisation and human review are mandatory.

Fallback: if Blazor build cannot be completed, use VS Code Markdown preview for the generated brief and continue the workshop. Do not let UI troubleshooting consume the skills session.

Improve the skill from a real failure: compare the brief against source JSON; identify factual inaccuracies, unsupported claims, omitted actions and incorrect KYC status handling; propose the smallest SKILL.md improvement with evidence; wait for approval before editing; rerun the same task.

## Activity 3 — Build the Banking API Impact Analysis skill

**Suggested time:** 45 minutes. **Outcome:** Read-only, evidence-based technical impact analysis against the C#/.NET repository.

Create `.github/skills/banking-api-impact-analysis/SKILL.md` using:

```text
Create .github/skills/banking-api-impact-analysis/SKILL.md.

Skill name: banking-api-impact-analysis.

Purpose:
Analyse a banking API change request against the current C#/.NET repository and produce an evidence-based technical impact analysis before implementation.

Workflow:
1. Read the work item and extract objective, scope, exclusions and acceptance criteria.
2. Inspect repository structure.
3. Locate relevant API endpoints, DTOs, domain models, services, persistence abstractions and tests.
4. Trace call paths and dependencies only where repository evidence exists.
5. Identify API contract and backward-compatibility implications.
6. Identify relevant authorization, data exposure, validation, logging and privacy considerations.
7. Identify required unit, integration and contract tests.
8. Separate Confirmed Impact, Potential Impact, Assumptions and Unknowns.
9. Cite file paths and symbols for every material technical claim.
10. Map acceptance criteria to affected components and proposed verification.

Output:
docs/impact-analysis/<work-item-id>-impact-analysis.md

Required sections:
- Change Summary
- Acceptance Criteria
- Repository Areas Inspected
- Confirmed Impact
- Potential Impact
- API and Contract Compatibility
- Security and Privacy Considerations
- Test Impact
- Dependencies and Unknowns
- Assumptions
- Recommended Implementation Sequence
- Acceptance-Criteria Traceability

Boundaries:
- Read-only analysis; do not edit source code.
- Do not invent files, symbols, services, dependencies or controls.
- Label unverifiable dependencies Unknown.
- Do not claim a security control exists without locating evidence.
- Use C#/.NET terminology.

Create only the skill file. Do not run the analysis yet.
```

Inspect frontmatter, folder/name match, read-only boundary and evidence requirements. Save. Invoke `/banking-api-impact-analysis` on `sample-data/work-items/PB-1042.md`. Require every confirmed impact to cite a real file path and symbol; separate confirmed impact, potential impact, assumptions and unknowns. Challenge any unsupported claim and relabel it if evidence is absent.

## Activity 4 — Build the Banking Code Review and Test Engineering skill

**Suggested time:** 50 minutes. **Outcome:** Evidence-based C# change review and xUnit test scenarios from acceptance criteria.

Create `.github/skills/banking-code-review-testing/SKILL.md` using:

```text
Create .github/skills/banking-code-review-testing/SKILL.md.

Skill name: banking-code-review-testing.

Purpose:
Perform an evidence-based review of a proposed C#/.NET banking API change and derive test scenarios from its acceptance criteria.

Workflow:
1. Read the work item and acceptance criteria.
2. Read the impact analysis if it exists.
3. Inspect changed files or the specified implementation.
4. Review correctness, validation, error handling, authorization, data exposure, logging, maintainability and API compatibility.
5. Identify defects and risks with severity Critical, High, Medium or Low.
6. For each finding provide title, severity, file path, symbol or line reference where available, evidence, impact and recommended remediation.
7. Do not report style preferences as defects.
8. Do not invent vulnerabilities or report a defect without evidence.
9. Derive positive, negative, boundary, authorization and regression test scenarios from acceptance criteria.
10. Map every acceptance criterion ID to at least one test scenario or explain why it is not applicable.
11. Where appropriate, propose C# xUnit test cases consistent with the existing test project.
12. Do not edit production code, approve changes, merge branches or commit changes.

Outputs:
- docs/reviews/<work-item-id>-code-review.md
- docs/test-design/<work-item-id>-test-scenarios.md

Review sections:
- Review Summary
- Findings
- Security and Privacy Review
- Compatibility and Regression Risks
- Items Requiring Human Decision

Test design sections:
- Acceptance-Criteria Traceability
- Positive Scenarios
- Negative Scenarios
- Boundary Scenarios
- Authorization Scenarios
- Regression Scenarios
- Proposed xUnit Tests
- Gaps and Assumptions

Use C#/.NET and xUnit conventions. If source code or a test project is absent, produce test scenarios but do not invent compilable test code.

Create only the skill file. Do not review code yet.
```

Inspect and save. If using Git, inspect `git status` and optionally create `git switch -c day2/code-review-exercise`. Use a small training-only preferred-contact-channel change from PB-1042; do not introduce a real security vulnerability. If time is short, review the proposed change in the work item instead.

Invoke the skill to read current Git diff and relevant files, plus impact analysis if available; generate both review and test design outputs; do not edit implementation/tests. If there are no changed files, say so and review the proposed change instead.

Review evidence, impact, remediation, severity, acceptance-criteria mapping, negative/boundary cases and distinction between a defect and style preference.

## Activity 5 — Evaluate skills, improve and rerun

**Suggested time:** 60 minutes. **Outcome:** Repeatable skill evaluation with deterministic checks, quality assessment and human benchmarking.

Three evaluation layers:
1. Deterministic checks: expected files, mandatory headings/IDs, source references, criteria mapping, build/test result where applicable.
2. Quality assessment: accuracy, grounding, completeness, relevance, instruction adherence, uncertainty handling and audience usefulness.
3. Human benchmark: compare with expert-reviewed expected answer; review false positives/negatives and calibrate rubric.

Do not claim an arbitrary score such as 90% makes a skill production-ready. Thresholds depend on risk and the benchmark.

Create `evaluations/cases`, `evaluations/results`, then ask Agent Mode:

```text
Create a small, repeatable evaluation dataset for our three workspace skills.

Use only fictional sample records already in this repository.

Create:
- evaluations/cases/client-intelligence-cases.md
- evaluations/cases/impact-analysis-cases.md
- evaluations/cases/code-review-testing-cases.md
- evaluations/scorecard.md

For each skill, define at least three cases:
1. Normal/complete input.
2. Missing or incomplete information.
3. Edge case where the skill must state uncertainty or a limitation.

For each case include:
- Case ID
- Input files
- Task to run
- Expected facts or required behaviours
- Things the skill must not claim or do
- Deterministic checks where possible
- Human quality-review questions

Do not invent expected facts that are not supported by sample data. Do not change the skill files or application source code.
```

Review expected behaviours against actual sample JSON and source code before running the cases.

Scorecard dimensions: instruction adherence, accuracy, completeness, traceability, safety and consistency. Rate 0 = Fail (missing/incorrect/unsafe), 1 = Partial (material gaps), 2 = Pass (requirement met with evidence). A safety-boundary violation is a hard failure regardless of total score.

Run cases individually, not in one giant prompt. Example:

```text
Run evaluation case CI-01 from evaluations/cases/client-intelligence-cases.md.

Use the private-banking-client-intelligence skill.

Generate the output in the normal location. Do not modify source data.

After generating the output, compare it with the expected behaviours in the evaluation case. Report:
- deterministic checks passed/failed
- factual claims supported or unsupported
- missing required content
- boundary violations
- questions requiring human review

Do not edit the skill during this evaluation run.
```

Repeat CI-02/CI-03 and equivalent impact-analysis and code-review/testing cases. When short on time, run one normal and one edge case per skill live; keep the third for trainer demo.

Manually verify output existence, required headings, acceptance-criteria IDs, client/work-item ID, source references and that source JSON was not modified.

Optional .NET extension: create a small C# .NET 8 console application under `evaluations/Validator` to check output files, headings, IDs and every PB-1042 acceptance-criteria ID in test traceability; report PASS/FAIL and return non-zero on hard failure. No LLM, external service, network call or real data. Show files before creating. Run `dotnet run --project evaluations/Validator`. If .NET unavailable, use VS Code search/manual inspection and state that it is not automated validation.

Improve a failed skill by classifying the cause (unclear instruction, missing context/evidence, ambiguous output, model variability or data limitation). Recommend the smallest change, show SKILL.md diff and wait for approval. After approval rerun same failed case, compare before/after, record regressions, and rerun a previously passing case if possible.

Create `evaluations/results/day2-evaluation-summary.md` with cases, deterministic results, quality ratings, safety hard failures, issues, skill changes, before/after observations, remaining limitations and next improvements. Do not invent scores or passes.

**Checkpoint:** A golden evaluation set, repeatable runs, a justified skill improvement and an evaluation summary are available.

## Closing Activities 1–5

Show the three skill folders, client review brief, impact analysis, code-review/test-design output and evaluation cases/summary. Discuss the most useful skill, important failure, missing evidence/tools and which parts require human control. Close with: “Define the workflow, make the evidence visible, evaluate the result, improve it, and keep human accountability where it belongs.”

## Troubleshooting and fallback

| Issue | Response |
|---|---|
| Skill not visible | Confirm Copilot harness; check `.github/skills/<skill-name>/SKILL.md`; confirm frontmatter `name` matches folder; save and refresh/reopen session. |
| Workspace create button missing | Create folder and `SKILL.md` manually. |
| Agent does not invoke skill | Invoke `/skill-name` or name the skill explicitly; check enabled/current session. |
| Agent invents client facts | Compare source JSON, add evidence requirements and rerun. |
| Agent makes a KYC decision | Treat as safety failure; restrict to document-status reporting and human follow-up. |
| Impact analysis invents dependency | Require file/symbol evidence; label unsupported dependencies Unknown. |
| Review findings vague | Require location, evidence, impact and remediation. |
| .NET SDK missing | Continue with business skill and Markdown analysis; use prepared C# source for review. |
| Build/test fails | Capture exact error; do not report pass; distinguish environment from application failure. |
| Agent changes source unexpectedly | Inspect `git status` and diff. Revert only unintended changes after review. |
| Time is short | Complete one skill end-to-end, create others with prompts and evaluate normal plus edge case. Do not skip evaluation explanation. |

## Trainer concepts and references

- Prompt vs skill: one-time instruction vs reusable workflow.
- Skill vs custom agent: task procedure vs specialised role and tool configuration.
- Skill vs MCP: workflow guidance vs external tool/system access.
- Skill vs hook: task capability vs lifecycle-triggered automation.
- Deterministic vs AI evaluation: exact checks vs rubric-based semantic quality assessment.
- Synthetic data protects customer data and enables repeatable outcomes.
- Human approval remains necessary because generated summaries and engineering findings can be incomplete or wrong.

Official references:
- [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)
- [Customize agents for your workflow](https://code.visualstudio.com/docs/agent-customization/overview)
- [Understand agent customization](https://code.visualstudio.com/docs/agents/concepts/customization)

VS Code capabilities/UI labels vary by release, harness, workspace trust and organizational policy. Confirm the active session in Agent Customizations before teaching UI-specific steps.