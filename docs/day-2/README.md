# Day 2 — Reusable Agent Skills, Evaluation and Spec-Driven Workflow

Day 2 is a hands-on workshop in a **separate fictional Private Banking workspace**. It is not a continuation of the Day 1 Order Refund codebase. Participants create reusable Copilot workspace skills, evaluate the skills against repeatable cases, and then build a work-item-driven specification workflow with independent validation and a human approval gate.

**Format:** Live demonstration and guided participant build. No slides.  
**Environment:** VS Code Agent workspace, Copilot harness, terminal and a local repository.  
**Scenario:** Fictional Private Banking / Private Clients application, with synthetic clients and change request `PB-1042`.  
**Duration:** Approximately 5 hours for Activities 1–5, followed by Activities 6–7 as a further 120–150-minute block. Adjust the timeboxes to the actual delivery window.

## Day 2 source runbooks

This participant guide consolidates these two runbooks, in their intended order:

1. **[Hands-on Workshop Runbook — Activities 1–5](01-workshop-activities-1-to-5.md)** — workspace setup, synthetic Private Banking scenario, three reusable skills, Blazor dashboard, skill evaluation, improvement and rerun.
2. **[Activities 6 and 7 Runbook](02-activities-6-and-7-spec-driven-automation.md)** — ADO work-item retrieval, specification generator, independent validator, deterministic validation, feedback/revision loop and human approval.

## Learning outcomes

By the end of Day 2, participants should be able to:
- Build and invoke workspace skills for business and engineering activities.
- Explain the distinction between prompts, skills, custom agents, MCP tools, hooks and instructions.
- Create an evidence-based client service review brief without making KYC, suitability or investment decisions.
- Analyse a C#/.NET banking API change using repository evidence.
- Perform a C# code review and derive xUnit test scenarios from acceptance criteria.
- Evaluate skills using golden cases, deterministic checks, a quality rubric and human benchmarking.
- Retrieve an ADO work item through an approved read-only integration or prepared fallback.
- Generate traceable requirements, a technical specification and an implementation plan.
- Independently validate specification artifacts, route structured feedback, limit revisions and stop for human approval.

## Activity map

| Activity | Focus | Suggested time |
|---|---|---:|
| 1 | Set up workspace and inspect Private Banking scenario | 20 min |
| 2 | Client Intelligence skill and Blazor dashboard | 45 min + 30–40 min UI |
| 3 | Banking API Impact Analysis skill | 45 min |
| 4 | Banking Code Review and Test Engineering skill | 50 min |
| 5 | Skill evaluation, improvement and rerun | 60 min |
| 6 | ADO-driven Spec-Driven Development automation | 60–75 min |
| 7 | Automated validation, feedback, bounded revisions and approval | 60–75 min |

## Workspace separation

Create and use a new workspace named `PrivateBanking-Skills-Workshop`. **Do not build this scenario inside the Day 1 Order Refund repository.** Keep the Day 1 project intact.

The starter structure created during Activity 1 is:

```text
PrivateBanking-Skills-Workshop/
├── .github/
│   ├── agents/
│   │   ├── spec-generator.agent.md
│   │   └── spec-validator.agent.md
│   └── skills/
│       ├── private-banking-client-intelligence/SKILL.md
│       ├── banking-api-impact-analysis/SKILL.md
│       └── banking-code-review-testing/SKILL.md
├── docs/
│   ├── client-reviews/
│   ├── impact-analysis/
│   ├── requirements/
│   ├── reviews/
│   └── test-design/
├── sample-data/
│   ├── clients/
│   │   ├── client-001.json
│   │   └── client-002.json
│   └── work-items/
│       ├── PB-1042.md
│       └── ado-<work-item-id>.json
├── scripts/
│   ├── Get-AdoWorkItem.ps1
│   └── Validate-Specification.ps1
├── src/
│   ├── PrivateBanking.Api/
│   └── PrivateBanking.Portal/
├── tests/PrivateBanking.Api.Tests/
└── evaluations/
    ├── cases/
    ├── results/
    └── scorecard.md
```

Not every path must exist at the start. Create the files during the activities.

## Critical safety boundaries

- Use fictional/synthetic client data only. Never paste real customer data, account numbers, KYC records, production source code, credentials or production logs into a model.
- The Client Intelligence skill may summarise service history and identify checklist gaps. It must not recommend investments, assess suitability, approve onboarding or make KYC/compliance decisions.
- Engineering findings must cite actual repository files and symbols. Distinguish confirmed impacts from potential impacts, assumptions and unknowns.
- Use only read-only ADO access in this workshop. Never update work items.
- The Spec Generator must not implement code, update ADO, create a PR or deploy.
- The Spec Validator is read-only. It reports findings and feedback; it does not edit the three specification artifacts.
- A validator PASS is not human approval. Do not start implementation in Activities 6–7.
- For the feedback loop, use a maximum of two revision cycles. Stop and escalate if the specification still fails.
- The Blazor portal is a local presentation layer only. It reads sample JSON and a Markdown brief generated separately by the skill; it does not invoke the Copilot skill or an LLM.

## Recommended execution order

Complete [Activities 1–5](01-workshop-activities-1-to-5.md) first. They create and evaluate the three workspace skills and build the small dashboard visualisation.

Then complete [Activities 6–7](02-activities-6-and-7-spec-driven-automation.md). Those activities build on the skills from Activities 2–4 and automate document generation and validation from an ADO work item ID.

## Completion evidence

At the end of Day 2, retain evidence that is safe to share:
- Three workspace `SKILL.md` files and the generated review brief.
- Blazor build/run result or documented fallback.
- Impact-analysis report and code-review/test-design outputs.
- Golden evaluation cases, scorecard and evaluation summary.
- ADO work-item source file (synthetic sample or sanitized normalized JSON).
- `spec-generator` and `spec-validator` custom agent definitions.
- Requirements, technical specification and implementation plan.
- Deterministic validation output, independent validation report and feedback.
- Revision log and explicit human approval decision.

Start with [Activities 1–5](01-workshop-activities-1-to-5.md).
