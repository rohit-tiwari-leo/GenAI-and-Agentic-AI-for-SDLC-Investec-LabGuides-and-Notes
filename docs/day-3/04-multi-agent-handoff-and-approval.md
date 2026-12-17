# 04 — Multi-agent handoff and approval lab

## Objective
Design a controlled handoff between agent roles using a machine-verifiable contract. The contract is more reliable than relying on an agent to remember the previous conversation.

## 1. Inspect the handoff schema
Open `schemas/handoff.schema.json` in the implementation repository.

The schema requires:
- `correlationId`, `issueId`, `commitSha`
- `specPath`, constrained to `docs/spec.md`
- `testSummary` with non-negative passed/failed counts and optional branch coverage percentage
- `reviewVerdict`: `PASS`, `CHANGES_REQUESTED` or `BLOCKED`
- `humanApproved`

Optional fields include `patchPath`, `approvedBy` and `retryCount` (maximum 2). Unknown properties are rejected.

## 2. Create a sample handoff
Create a scratch JSON file outside the tracked application source, for example `artifacts/day3-handoff.sample.json`. Use synthetic values only. Example:

```json
{
  "correlationId": "demo-correlation-001",
  "issueId": "ISSUE-42",
  "commitSha": "1234567abcdef",
  "specPath": "docs/spec.md",
  "patchPath": null,
  "testSummary": {
    "passed": 24,
    "failed": 0,
    "branchCoveragePct": 86.5
  },
  "reviewVerdict": "PASS",
  "humanApproved": false,
  "approvedBy": null,
  "retryCount": 0
}
```

These are illustrative values for schema practice, not a claim about the current repository's test count or coverage.

## 3. Review the state transition
Discuss and document a workflow such as:

```text
Requirement analysis
  -> Impact analysis
  -> Specification draft
  -> Specification approval (human)
  -> Implementation plan
  -> Developer proposal
  -> Automated tests and quality checks
  -> Reviewer verdict
  -> Human approval
  -> Merge/deployment through protected controls
```

The controller/orchestration service should own state transitions. Agents return structured outputs; they do not independently grant themselves permission to move the workflow to an approved state.

## 4. Test negative cases conceptually
Check how the contract should reject:
- Missing `humanApproved`.
- Invalid `reviewVerdict`.
- Empty correlation or issue ID.
- A `specPath` other than `docs/spec.md`.
- Negative test counts or coverage above 100.
- Retry count above 2.
- Unrecognized properties.

Use a JSON Schema 2020-12 validator available in your environment if you want to execute validation. The schema alone does not prove that the current application is enforcing it at runtime; verify the consumer and validation code before claiming enforcement.

## 5. Approval and separation of duties
A `PASS` verdict is not the same as human approval. Keep the reviewer read-only and prevent an authoring agent from approving its own output. Record approver identity, decision, timestamp, evidence and the exact commit/patch being approved.

## Copilot prompt
```text
Act as an architecture reviewer. Inspect schemas/handoff.schema.json and the current orchestration implementation. Do not edit files.
Explain which fields make a handoff auditable, which constraints are enforced by the schema, and which business rules still require application-level validation. Identify any path where an agent could bypass human approval or advance workflow state without authorization. Cite exact files and methods. Do not assume a schema is enforced unless you find the validator invocation.
```

## Checkpoint
Present one valid sample handoff and at least three invalid cases. Explain why structured handoff contracts improve traceability, replayability and governance.
