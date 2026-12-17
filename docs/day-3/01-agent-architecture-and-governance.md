# 01 — Agent architecture and governance

## 1. Agent versus workflow
An agent can use a model to interpret context, select from an explicitly available set of tools and propose a next action. An engineering workflow is the larger controlled process around it: identity, policy, state transitions, tool execution, validation, retries, audit evidence and approval.

Do not make the model the system of record for workflow state. Keep state transitions and authorization in deterministic application code.

## 2. Reference architecture in the implementation repository
Open `docs/ARCHITECTURE.md` in the implementation repository. The solution separates:
- `OrderRefund.Api`: business API and refund domain.
- `OrderRefund.Agent`: separate .NET console agent demonstration.
- Read-only repository tools: constrained file reads and local test execution.
- `DiagnosticReport`: evidence and recommendation presented for human review.
- Human approval and deployment: separate from agent reasoning and code generation.

The architecture document identifies untrusted inputs (API requests, tool arguments, repository text, issues, logs and PR descriptions) and calls out reviewer/deployment separation.

## 3. Six-agent workflow: reason about responsibilities
For a multi-agent SDLC workflow, define responsibilities and permissions before prompts:
1. Requirement analysis — clarify the work item and produce traceable requirements.
2. Impact analysis — identify affected components, contracts, tests, dependencies and risks.
3. Specification — convert approved requirements and impact findings into a testable specification.
4. Implementation planning/developer — propose a bounded plan and implementation changes.
5. Testing — design and execute tests, report evidence and gaps.
6. Review/governance — assess quality, security, policy and readiness; cannot approve its own work.

Treat these as logical roles. An agent role is not automatically a separately deployed service, nor does an IDE MCP connection automatically become an application integration. Confirm the actual implementation and configured tools in your checkout.

## 4. Required controls
- Least privilege: expose only the tools needed by each role.
- Input validation: treat model-generated tool arguments as untrusted.
- Path sandboxing: reject rooted paths and traversal outside the repository.
- Command allow-list: do not pass arbitrary model text to a shell.
- Bounded execution: maximum steps, timeout, retry budget and token/cost budget.
- Separation of duties: authoring agent cannot approve its own work.
- Human gates: approval before applying consequential changes, merging or deploying.
- Auditability: correlation ID, actor/agent role, tool name, timestamps, result and approval record.
- Data protection: do not send secrets, customer PII or production logs to prompts.

## 5. Leadership discussion
For each proposed agent, ask:
- What business outcome does this role improve?
- What data can it read?
- Which tools can it invoke?
- What is the maximum impact of a mistaken action?
- What is deterministic and what is model-dependent?
- What evidence must be produced?
- Who owns the approval and rollback decision?

## Checkpoint
Write a one-page responsibility matrix for the six roles. Include inputs, outputs, allowed tools, prohibited actions, quality checks, handoff recipient and human decision point. Do not grant every role identical permissions.
