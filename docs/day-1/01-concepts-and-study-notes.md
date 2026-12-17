# 01 — Agentic AI and Modern SDLC: Study Notes

## 1. Generative AI in software engineering

Generative AI (GenAI) produces content from learned patterns and supplied context. In software engineering, it can help explain unfamiliar code, draft requirements and documentation, generate code and tests, suggest refactorings, summarise logs and identify potential risks.

A model response is a proposal, not proof of correctness. It can be incomplete, inconsistent with the repository or confidently wrong.

## 2. Assistant, coding agent and deterministic workflow

| Concept | Typical behaviour | OrderRefund example |
|---|---|---|
| AI assistant | Responds to a user request using supplied context | Ask Copilot to explain RefundService |
| Coding agent | Pursues a goal through multiple steps and tools within configured permissions | Ask Copilot Agent Mode to inspect files, edit code and run dotnet test |
| Deterministic workflow | Executes explicit programmed rules and steps | Build, test, schema validation and approval checks |
| Agentic workflow | Combines model-driven reasoning with tools, state and control policies | Requirement analysis followed by implementation and review |

An application does not become safe merely because it uses multiple agents. Tool permissions, bounded execution, validation, traceability and human oversight must be designed.

## 3. The SDLC with AI assistance

~~~text
Discover → Specify → Plan → Build → Test → Review → Release → Observe
~~~

| Stage | Useful AI assistance | Verification |
|---|---|---|
| Discover | Clarify stakeholder needs | Product-owner confirmation |
| Specify | Draft functional/non-functional requirements | Review and acceptance criteria |
| Plan | Identify components, dependencies and sequence | Architecture review |
| Build | Generate code and documentation | Build, static checks and diff review |
| Test | Suggest test cases and fixtures | Execute tests and inspect assertions |
| Review | Identify defects and risks | Human review and policy gates |
| Release | Prepare release notes/configuration | Protected pipeline and approval |
| Observe | Summarise telemetry and incidents | Operational evidence and incident process |

Day 1 concentrates on specifying, planning and building. The following days extend the same scenario into testing, multi-agent workflows, evaluation and delivery governance.

## 4. Bounded autonomy

A practical progression:

1. **Assistive:** proposes content or changes; a person applies them.
2. **Supervised execution:** performs permitted tasks but pauses at defined review and approval gates.
3. **Controlled autonomy:** performs a bounded set of actions under explicit policy, monitoring, rollback and escalation controls.

Do not equate a generated patch with an approved change. Reading files, editing code, running commands, pushing branches, merging pull requests and deploying are distinct capabilities and permissions.

## 5. Anatomy of an engineering agent

An engineering agent typically combines:
- **Model:** generates responses and performs reasoning.
- **Instructions:** define role, standards and boundaries.
- **Context/memory:** supplies relevant requirements, code and prior results.
- **Tools:** enable actions such as reading files or running tests.
- **Orchestration:** manages task sequence, state and hand-offs.
- **Guardrails/evaluation:** validate outputs and restrict unsafe actions.

The model is only one component. An agent with broad tools and weak controls can create more risk than a simple assistant.

## 6. Prompt anatomy

| Element | What to specify |
|---|---|
| Role | Perspective the model should adopt |
| Objective | Task to complete |
| Context | Repository files, requirement IDs and constraints |
| Instructions | Ordered work to perform |
| Constraints | Prohibited actions and technical boundaries |
| Output contract | Expected format and files |
| Verification | Evidence needed to demonstrate correctness |

Example:

~~~text
Role: Act as a senior .NET engineer reviewing a proposed refund feature.

Objective: Identify missing acceptance criteria in the supplied business requirement.

Context: Read docs/requirements.md and docs/spec.md.

Instructions:
1. Compare every business rule with the technical specification.
2. Identify ambiguity, contradictions and missing decisions.
3. Ask focused questions; do not invent business rules.
4. Map each confirmed rule to a testable acceptance criterion.

Constraints:
- Do not modify source code.
- Do not change business policy.
- Do not claim a requirement is confirmed when it is ambiguous.

Output:
A table containing requirement, current interpretation, ambiguity,
question for the product owner and proposed acceptance criterion.
~~~

## 7. Context and grounding

A model's answer depends on the context supplied to it. Relevant context can include repository files, selected code, instructions, test output and architecture notes.

Good practice:
- Reference the precise files needed using #file.
- Ask the agent to inspect the repository before proposing changes.
- Distinguish observed facts from assumptions.
- Ask for file paths and evidence supporting findings.
- Avoid unrelated context that obscures the task.
- Verify generated identifiers and types against actual source.

Prompt quality is not only wording; it is also the relevance and authority of the supplied context.

## 8. Copilot interaction modes

- **Inline completion:** local code suggestions while editing.
- **Chat/Ask:** explanations, questions and design exploration.
- **Plan Mode:** inspect context and propose a plan before implementation, where available.
- **Agent Mode:** multi-step work, file edits and tool execution subject to configured permissions and approval.
- **Repository instructions:** persistent project conventions, such as .github/copilot-instructions.md.
- **Reusable prompt files:** repeatable task workflows, such as .github/prompts/grill-me.prompt.md.

Exact labels and capabilities can change by Copilot version and account entitlement. The /grill-me workflow is repository-defined, not a universal built-in command.

## 9. Human-in-the-loop controls

A review gate must occur before the consequential action:
- Product owner confirms ambiguous business rules.
- Technical lead approves architecture and implementation plan.
- Reviewer checks the diff and test evidence.
- Release owner authorises production deployment.

A model-generated statement that approval has occurred is not approval. Approval must come from the authorised person or control system.

## 10. Key terms

| Term | Meaning |
|---|---|
| Agent | Model-driven component pursuing a task using context and possibly tools |
| Tool | Capability an agent can invoke |
| Bounded autonomy | Autonomy restricted by explicit permissions, limits and policies |
| Context window | Amount of information a model can consider in one interaction |
| Hallucination | Unsupported or fabricated model output |
| Grounding | Connecting an answer to supplied or retrieved evidence |
| Spec-Driven Development | Development guided by an explicit, reviewed specification |
| Acceptance criterion | Observable condition used to determine whether a requirement is satisfied |
| Human-in-the-loop | Human review or decision embedded in a workflow |
| Traceability | Ability to link requirements to design, code and tests |

## Knowledge check

1. Why is a model response not evidence that a requirement has been satisfied?
2. What distinguishes an assistant from a tool-using coding agent?
3. Why should implementation wait until important business ambiguities are resolved?
4. Which controls should remain deterministic even when agents are used?
5. What makes an approval gate enforceable rather than merely advisory?

Suggested answers: correctness needs independent verification; agents can use tools and work through multiple steps; ambiguous policy must be confirmed by an accountable stakeholder; build/test/schema/policy/state gates should be deterministic where possible; approval must be recorded by an authorised identity before the protected action.
