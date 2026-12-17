# 03 — Lab: Interrogate Requirements and Produce a Specification

## Objective

Convert the OrderRefund business requirement into a technical specification precise enough to implement and test. Use GitHub Copilot as a requirements-analysis partner, while keeping business decisions with the accountable product owner or participant.

## Files used

- Input: docs/requirements.md
- Output: docs/spec.md
- Traceability reference: docs/TRACEABILITY.md
- Reusable prompt: .github/prompts/grill-me.prompt.md

## Step 1 — Understand the business requirement

Open docs/requirements.md in VS Code. Read the business goal and each in-scope behaviour before asking Copilot to analyse it.

Pay particular attention to:
- Refund window: exactly 30 x 24 hours from DeliveredAtUtc, measured in UTC.
- Digital and final-sale exclusions.
- 15% restocking fee for non-defective items; no fee for defective items.
- Quantity must be positive and must not exceed purchased quantity.
- Decimal arithmetic and two-decimal rounding away from zero.
- Idempotency key and duplicate-request behaviour.
- Unknown order/item references.
- Machine-readable ProblemDetails errors.
- Structured operational logging without PII or credentials.

Do not assume the code already implements every rule. This exercise begins with the business contract.

## Step 2 — Interrogate the requirement

Open Copilot Chat and attach docs/requirements.md. If the repository prompt file is available, use it as the repeatable /grill-me workflow. Otherwise paste:

~~~text
Act as a senior business analyst and .NET solution architect.

Read docs/requirements.md carefully. Do not generate code and do not edit files.

Interrogate implementation-critical ambiguity. Ask questions about:
1. The exact 30-day boundary and UTC handling.
2. Whether the time window uses elapsed duration or calendar dates.
3. Digital and final-sale exclusions.
4. Defective versus non-defective fee treatment.
5. Partial quantity and purchased quantity validation.
6. Decimal precision and midpoint rounding.
7. Idempotency-key scope and duplicate behaviour.
8. Unknown order/item behaviour and HTTP error contract.
9. Audit logging and prohibited data.

For each question:
- Explain why the decision matters.
- State options without choosing a business rule on my behalf.
- Identify the downstream specification and test affected.

Ask questions in a manageable sequence. Do not assume an answer.
At the end, summarise confirmed decisions, unresolved questions and assumptions.
~~~

Answer using the agreed training scenario. If the source does not specify a business decision, label the answer as a training assumption and obtain facilitator confirmation. Do not let Copilot invent policy.

## Step 3 — Compare requirement and current specification

Open docs/spec.md and ask:

~~~text
Compare docs/requirements.md with docs/spec.md.

Create a traceability table with:
- requirement statement;
- matching specification section or FR identifier;
- matching acceptance criterion;
- ambiguity or omission;
- clarification question.

Do not edit either file yet. Do not silently resolve contradictions.
Identify any requirement that has no testable acceptance criterion.
~~~

Review the comparison yourself. Check that the time boundary, exclusions, fee, quantity, rounding, idempotency, lookup and error behaviours are represented.

## Step 4 — Refine docs/spec.md

After confirming decisions, ask Copilot:

~~~text
Update docs/spec.md using docs/requirements.md as the business source
and only the confirmed decisions from this discussion.

Requirements:
1. Preserve the existing API contract unless a confirmed requirement requires change.
2. Give every functional requirement a stable ID (FR-1, FR-2...).
3. Give every acceptance criterion a stable ID (AC-1, AC-2...).
4. State exact boundary behaviour and rounding mode.
5. Define success and error outcomes, including HTTP status and
   ProblemDetails expectations.
6. Include relevant non-functional requirements.
7. Add a requirement-to-acceptance-criterion mapping.
8. Record unresolved questions instead of inventing answers.

Do not modify C# files, tests, project files or configuration.
Show the proposed diff and explain each material change before I accept it.
~~~

Inspect the full diff. Confirm that every material business rule remains represented and no unsupported policy was introduced.

## Step 5 — Validate acceptance criteria

Use this checklist:
- Is each criterion observable and independently testable?
- Does it state the condition/input and expected outcome?
- Are boundary and negative cases explicit?
- Are monetary amounts exact to two decimal places?
- Are HTTP status codes and error bodies defined?
- Does it avoid exposing stack traces or sensitive data?
- Does each criterion have a unique stable ID?

Examples from the training scenario (verify the exact current wording and IDs in docs/spec.md before relying on them):

| Scenario | Expected behaviour |
|---|---|
| Standard eligible $100 item, non-defective | Gross $100; 15% fee $15; refund $85 |
| Eligible $100 defective item | Fee $0; refund $100 |
| Exactly 30 days since delivery | Eligible |
| 30 days plus one second | Rejected |
| Digital or final-sale item | Rejected according to the specified API error contract |
| Quantity zero or above purchased quantity | Rejected |
| Same idempotency key reused | Duplicate behaviour follows the specified contract |
| $10.10 gross at 15% fee | Fee $1.52; verify rounding rule |

Avoid duplicate acceptance-criterion IDs. If one criterion covers multiple boundary cases, use sub-cases or distinct IDs as defined by the specification.

## Step 6 — Independent specification review

Ask Copilot:

~~~text
Review docs/spec.md as an independent specification reviewer.

Find contradictory rules, ambiguous language, untestable acceptance
criteria, missing failure cases and unsupported assumptions.

Return findings with section references and severity.
Do not edit the file. Separate confirmed gaps from suggestions.
~~~

Resolve material issues with the accountable stakeholder. Save docs/spec.md and inspect the complete file, not only the changed section.

## Expected deliverables

- Reviewed docs/spec.md.
- Requirement-to-acceptance-criterion mapping.
- Explicit list of unresolved questions or confirmed training assumptions.
- Evidence that no source code was changed during requirements analysis.

## Completion checkpoint

Explain why it is risky to ask Copilot to implement a requirement before clarifying the exact 30-day boundary, idempotency behaviour and API error contract.
