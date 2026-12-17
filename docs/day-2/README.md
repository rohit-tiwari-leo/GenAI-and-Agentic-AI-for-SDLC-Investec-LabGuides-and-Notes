# Day 2 — Reusable Agent Skills, Evaluation and Spec-Driven Workflow

Day 2 is a hands-on workshop in a separate fictional Private Banking workspace. It is not a continuation of the Day 1 Order Refund codebase.

## Learning outcomes

By the end of Day 2, participants should be able to:
- Build and invoke reusable Copilot workspace skills for business and engineering activities.
- Explain prompts, skills, custom agents, MCP tools, hooks and instructions.
- Produce an evidence-based Private Banking client service brief without making KYC, suitability or investment decisions.
- Analyse a C#/.NET banking API change using repository evidence.
- Perform a C# code review and derive xUnit test scenarios from acceptance criteria.
- Evaluate skills with golden cases, deterministic checks, a quality rubric and human benchmarking.
- Retrieve an ADO work item through an approved read-only integration or prepared fallback.
- Generate traceable requirements, technical specification and implementation plan.
- Independently validate artifacts, route structured feedback, bound revisions and stop for human approval.

## Day 2 learning path

| Sequence | Topic | Participant guide |
|---|---|---|
| Activities 1–5 | Private Banking workspace, three skills, Blazor visualisation and skill evaluation | [01 — Workshop Activities 1–5](01-workshop-activities-1-to-5.md) |
| Activities 6–7 | ADO-driven specification generation, independent validation and approval gate | [02 — Activities 6–7: Spec-Driven Automation](02-activities-6-and-7-spec-driven-automation.md) |

## Workspace separation

Create a new workspace named `PrivateBanking-Skills-Workshop`. **Do not build the Private Banking exercise inside the Day 1 Order Refund repository.** Keep the Day 1 project intact.

The guides use synthetic client records and sample change request `PB-1042`. Use only the approved ADO read-only route or prepared sample story.

## Safety boundaries

- Use fictional/synthetic client data only. Never paste real client data, credentials, KYC records or production material into a model.
- The client skill can summarize service history and flag missing documents, but cannot make KYC/compliance, investment or suitability decisions.
- Engineering findings must cite real repository files/symbols and distinguish confirmed impact from potential impact, assumptions and unknowns.
- Use ADO read-only access. Do not update work items.
- The Specification Generator must not implement code, update ADO, create a PR or deploy.
- The Specification Validator is read-only; it reports findings and feedback but does not edit specification artifacts.
- A validation PASS is not human approval. Do not begin implementation in Activities 6–7.
- Limit feedback to two revision cycles; stop and escalate if still failing.
- The Blazor dashboard is a local presentation layer reading sample JSON and a separately generated Markdown brief; it does not invoke the Copilot skill or call an LLM.

## Completion criteria

Day 2 is complete when participants can show:
- Three workspace `SKILL.md` files and a generated client review brief.
- Blazor build/run evidence or documented fallback.
- Impact analysis and code review/test-design outputs with evidence.
- Golden evaluation cases, scorecard and evaluation summary.
- ADO work-item source (synthetic sample or sanitized normalized JSON).
- Specification Generator and Validator definitions.
- Requirements, technical specification and implementation plan.
- Deterministic validation output, independent validation report and feedback.
- Revision log and human approval decision.
- No code implementation, ADO update, PR creation or deployment during Activities 6–7.

Start with [Activities 1–5](01-workshop-activities-1-to-5.md), then complete [Activities 6–7](02-activities-6-and-7-spec-driven-automation.md).
