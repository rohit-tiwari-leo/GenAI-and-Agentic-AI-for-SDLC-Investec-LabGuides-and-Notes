# 04 — Adversarial Review: Race Conditions and Payment Reservation Integrity

## Goal

Use the Adversarial Scenario Reviewer to analyse a synthetic payment-reservation workflow. Explore concurrency, lost responses, duplicate requests, unknown outcomes and recovery. This is a simulation only; it does not connect to a bank or payment network.

## 1. Understand the failure scenario

A channel submits a payment initiation request. Two application instances may process requests concurrently. The account service reserves funds, but the response is delayed or lost before the channel receives confirmation. The channel sees a timeout and does not know whether the reservation succeeded. A retry could create a duplicate reservation. An unresolved reservation may reduce available balance for later payments.

Key principles:
- A timeout does not prove the remote operation failed.
- The caller may have an unknown outcome.
- Correlate and query the original request.
- A retry must not create a second reservation.
- Reservations need a defined lifecycle and recovery path.
- The correct design depends on business rules and service architecture.

## 2. Distinguish failure concepts

| Concept | Meaning |
|---|---|
| Race condition | Result depends on timing/interleaving of concurrent operations |
| Lost update | Concurrent writes overwrite or fail to reflect an update |
| Out-of-order response | A later operation response arrives before an earlier one |
| Duplicate processing | Same logical request is processed more than once |
| Unknown outcome | Caller timed out/lost response and cannot know whether remote operation completed |
| Orphaned reservation | Reservation remains active without expected continuation or resolution |
| Distributed transaction | Business operation spans multiple independently managed services/resources |
| Deadlock | Participants wait indefinitely for resources/conditions held by one another |

An orphaned reservation or resource starvation is not automatically a classical deadlock. Use precise terminology.

## 3. Create synthetic scenarios

Create sample-data/payment-scenarios/reservation-timeout.json:

~~~json
{
  "scenarioId": "PAY-RACE-001",
  "description": "Reservation succeeds but the response is lost before the channel receives confirmation.",
  "accountId": "SYNTH-ACCOUNT-001",
  "paymentId": "SYNTH-PAYMENT-001",
  "initialAvailableBalance": 1000.00,
  "paymentAmount": 700.00,
  "reservationState": "Reserved",
  "channelObservedState": "TimedOut",
  "subsequentPaymentAmount": 200.00,
  "expectedQuestions": [
    "Can the channel determine whether the original reservation succeeded?",
    "Can retrying the original request create a duplicate reservation?",
    "How is the reservation released or committed?",
    "Can an unresolved reservation remain active indefinitely?",
    "What reconciliation mechanism detects the unresolved outcome?"
  ],
  "safety": "Synthetic training scenario only. No real payment or account is involved."
}
~~~

Create sample-data/payment-scenarios/duplicate-payment.json:

~~~json
{
  "scenarioId": "PAY-RACE-002",
  "description": "The same payment initiation message is delivered twice.",
  "paymentId": "SYNTH-PAYMENT-002",
  "accountId": "SYNTH-ACCOUNT-001",
  "amount": 150.00,
  "deliveryCount": 2,
  "expectedBehaviour": "The same logical payment must not reserve funds twice."
}
~~~

## 4. Run adversarial analysis

In VS Code Agent Mode, invoke AdversarialScenarioReviewer:

~~~text
Use the AdversarialScenarioReviewer to analyse the payment reservation scenarios in sample-data/payment-scenarios.

Inspect the supplied C# payment orchestration and account reservation code, if present.

Focus on:
1. Two concurrent payment requests against the same account.
2. A reservation that succeeds but whose response is lost.
3. A channel retry after timeout.
4. Duplicate message delivery.
5. A reservation that remains active indefinitely.
6. A later payment rejected because available balance is reduced by an unresolved reservation.
7. Service restart while a reservation is pending.
8. Out-of-order responses or events.

For each scenario:
- Show the event sequence.
- Identify the state at each service boundary.
- Identify what the caller knows and does not know.
- Identify code or contract evidence.
- Distinguish confirmed defects from risks and unknowns.
- Recommend a deterministic test.

Do not change code. Do not claim a scenario is a confirmed defect unless the implementation supports that conclusion.
~~~

Require code/file/symbol evidence for confirmed defects. Hypothetical scenarios remain labelled as risks or unknowns.

## 5. Review the controls

Check whether the reviewer considered:
- Idempotency key or unique payment identifier.
- Reservation identifier and lifecycle.
- Atomic balance/reservation update.
- Optimistic concurrency or another account-level consistency mechanism.
- Unknown-outcome handling.
- Status inquiry using the original payment ID.
- Bounded retries and backoff.
- Reservation expiry and release rules.
- Compensation when downstream processing fails.
- Reconciliation for stuck intermediate states.
- Correlation IDs and audit trail.

An in-process lock or SemaphoreSlim protects only resources inside that process. It does not coordinate multiple application instances. Cross-instance consistency generally requires database-level concurrency control, transactional updates, distributed coordination or a service-owned reservation operation.

Idempotency prevents duplicate logical processing; it does not by itself release a reservation that was successfully created and then abandoned.

## 6. Derive deterministic xUnit tests

Prompt:

~~~text
Based on the payment reservation review, create a test design using C# and xUnit.

Include:
1. Two requests attempting to reserve against the same available balance.
2. A reservation succeeds but the caller observes a timeout.
3. The caller retries with the same idempotency key.
4. The same message is delivered twice.
5. The reservation expires and is released according to policy.
6. A payment status query returns the original reservation outcome.
7. A service restart occurs while a reservation is pending.
8. Two different payment IDs compete for the same account balance.

For asynchronous ordering tests, use TaskCompletionSource or another deterministic coordination technique. Do not rely on arbitrary Thread.Sleep delays to make the race happen.

For every test, state the invariant being protected. Do not write a test that assumes a specific implementation unless the design requires it.
Do not change production code yet.
~~~

Example invariants:
- Available balance never becomes negative.
- Same payment ID/idempotency key creates one logical reservation.
- Same idempotency key with different payment details is rejected.
- Unknown outcome can be resolved by querying the original payment ID.
- Only valid reservation state transitions are accepted.
- Expiry/release is idempotent.

## 7. Implement a small simulation

Ask DeveloperAgent to implement a deliberately small domain/application model, not a real banking ledger:

~~~text
Implement a synthetic payment reservation state model and service in C#.

Requirements:
- Training simulation only; synthetic account and payment identifiers.
- Model states: Requested, Reserved, Committed, Released, Expired, UnknownOutcome.
- Require a stable payment ID and idempotency key.
- Repeating the same payment ID and idempotency key returns the existing logical result rather than creating a second reservation.
- A conflicting request using the same idempotency key with different payment details is rejected.
- The account service owns the balance check and reservation operation.
- The reservation operation enforces the balance invariant atomically within the selected persistence abstraction.
- Do not rely on an in-process lock as the only protection for a multi-instance deployment.
- Do not implement real payment processing or connect to a bank.
- Add xUnit tests for duplicate requests, competing reservations, invalid transitions and unknown outcome handling.
- Explain which guarantees are only in-memory simulation guarantees and what a production database-backed implementation would still require.
- Build and run tests. Report exact results.
~~~

Review the implementation and test results. Distinguish in-memory guarantees from production database/distributed guarantees.

## 8. Perform a second-pass review

~~~text
Review the revised payment reservation implementation again.

Challenge the previous findings. Identify:
- Which risks are now addressed?
- Which risks remain?
- Which guarantees depend on the in-memory implementation?
- What would change with multiple service instances?
- What happens if the process crashes after the reservation is persisted but before the response is returned?
- What happens if a retry arrives after the reservation has been committed?
- What happens if the reservation expiry process runs twice?

Do not assume the fix is correct merely because tests pass. Cite code evidence and identify untested failure modes.
~~~

## Checkpoint

You should have an event sequence for timeout/duplicate/concurrent cases, an evidence-based adversarial report, deterministic test ideas, and a small simulation with xUnit tests or a documented review of the prepared implementation.
