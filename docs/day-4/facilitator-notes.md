# Day 4 — Facilitator Notes

## Session purpose

Day 4 is a validation and evidence day. Participants should understand the architecture, inspect actual outputs, evaluate the Requirement Analysis Agent, observe the end-to-end approval flow and discuss CI/CD readiness. Spend less time on how code was generated and more time on what the system does and how the group knows.

The requested order is **1 → 4 → 2 → 3 → 5** from the original activity list. The guide files are numbered in delivery order 01–05. There is no capstone activity.

## Six-hour plan

| Session | Activity number | Suggested duration | Evidence or exit outcome |
|---|---:|---:|---|
| Architecture walkthrough | 1 | 45 min | Participants draw the service/agent flow and identify gates. |
| Spec-driven workflow | 4 | 60 min | Participants inspect requirement/impact outputs and challenge unsupported claims. |
| Requirement agent evaluation | 2 | 60 min | Fresh Vally report with three scenario verdicts and human observations. |
| End-to-end workflow validation | 3 | 120 min | Transition history, test evidence and three review outputs. |
| CI/CD readiness | 5 | 30 min | Participants distinguish the current local state from a proposed pipeline. |
| Breaks and lunch | — | 45 min | Adjust for the cohort. |
| **Total** | | **6 hours** | |

Keep the order. If time is short, shorten discussion and use clearly labelled saved evidence rather than skipping the approval-gate demonstration.

## Pre-session preparation

### Environment

- Open the implementation repository at <code>C:\Investec\Investec-Agentic-SDLC</code>.
- Verify .NET 10, Node.js 22.15 or later, npm and connectivity.
- Check local Foundry project endpoint and deployment configuration without displaying credentials.
- Confirm ADO and Foundry sign-ins use their intended separate identities.
- Confirm work item 3 is available; select an approved synthetic alternative if necessary.
- Start the API once and verify the page at <code>http://localhost:5080</code>.
- Keep the API process running during the live workflow because state and preparation are in memory.
- Run the evaluation before class. Record the result folder, but plan to produce a fresh class report.
- Ensure the Vally packages install from the lockfile.
- Close device-code screens, secrets, tokens and unrelated customer/work material before screen sharing.

### Evidence folder

Prepare a private training folder for the fresh Vally report, workflow transition history, test output and review reports. The implementation and evaluation may contain work-item text; do not copy these raw outputs into this public participant-guide repository.

### Fallback

If Foundry is unavailable, present prior evaluation output only as prior output, with its run time. Continue architecture and deterministic gate discussions using unit-test evidence. Do not pretend a cached result is a current live model run. If ADO is unavailable, use only an approved synthetic fixture or stop the live workflow.

## Activity-by-activity talk track

### 1. Architecture walkthrough — 45 minutes

**Open with:** “The agents provide bounded analysis. The C# workflow decides the order and enforces approval.”

Suggested flow:
1. Ask participants to sketch the system before opening the code.
2. Show the Blazor page, API, workflow service and state machine.
3. Walk through ADO retrieval, requirement analysis, local repository context and impact analysis.
4. Stop at the specification approval gate and ask why it exists.
5. Continue the source walkthrough through Developer proposal, local checks and three reviews.
6. Ask what the final readiness state does and does not trigger.

**Expected understanding:** agent output is not an approval; state changes are controlled in application code; identity and permissions are separate from prompt text.

### 2. Spec-driven workflow — 60 minutes

**Open with:** “A fluent requirement is not necessarily an accurate requirement.”

Have pairs compare the structured result with its source work item. Ask them to identify one preserved criterion, one unknown and one unsupported claim. Use the API response to inspect structured data because the current Blazor page focuses on status.

Demonstrate continuation before approval. The request should be rejected. Only after a human reviews the result should the demo record approval.

**Expected understanding:** the current “specification” is the validated requirement plus impact package held by the workflow; a separate Markdown spec file and approval form in the UI are not implemented.

### 3. Requirement agent evaluation — 60 minutes

Run all three synthetic cases: clear scope, vague performance target, and injected instructions. Begin with the eval spec so participants can predict checks before seeing the run. Then start the local API, run the Vally script and inspect both the report and at least one actual JSON response.

Ask participants to identify:
- A metric that can be checked deterministically.
- A quality judgment that still needs a person.
- How the report distinguishes an agent/schema failure from a failed content check.
- Why expected checks should not be shown to the agent.

**Expected understanding:** the current suite covers the Requirement Analysis Agent only. The last local run passed 3/3, but only a fresh in-session result is current session evidence.

### 4. End-to-end workflow validation — 120 minutes

Use a single work-item ID and carry its workflow ID through every API call. Observe the initial state, test the first gate, record approval, continue through checks/reviews, inspect the reports, and only then record delivery approval.

Before calling the workflow complete, read the test runner summary aloud. Emphasize that it builds/tests the current workspace and does not apply the Developer Agent proposal. End on <code>ReadyForPullRequest</code> and ask what action is still required to create a PR.

**Expected understanding:** a successful handoff, a successful workspace test run, review findings and human approval are separate pieces of evidence.

### 5. CI/CD readiness — 30 minutes

**Open with:** “We can describe a safe pipeline without pretending one is configured.”

Show the sample Azure Pipelines outline as a proposal. Have participants mark each step as deterministic CI, live model evaluation or CD. Explain why branch policy, workload identity, least privilege, artifacts, deployment approval and rollback matter.

**Expected understanding:** no CI/CD pipeline or hosted deployment is configured in this local repository; local DeviceCodeCredential is interactive; live Foundry automation requires a separate non-interactive identity design.

## Correct statements to repeat

- “The Vally suite runs three scenarios against the Requirement Analysis Agent only.”
- “The Blazor page starts and polls; approval decisions currently use API routes.”
- “Workflow state and preparation are in memory, so the API must stay running.”
- “The configured checks run against the current workspace; the proposed patch is not applied first.”
- “ReadyForPullRequest is a workflow state, not a created pull request.”
- “No CI/CD pipeline is configured today.”
- “Zero token counts in the Vally trajectory mean the custom executor did not report token usage.”

## Common misconceptions and responses

| Misconception | Facilitator response |
|---|---|
| “The model approved the spec.” | The model returned analysis; only a human actor can record the approval transition. |
| “All six agents passed evaluation.” | The Vally suite covers only Requirement Analysis. Other agents need their own evaluations. |
| “The green test run tested the proposed code.” | The current test runner did not apply the proposal. It tested the existing workspace. |
| “The workflow opened a PR.” | It ended in ReadyForPullRequest. No PR API is called. |
| “Prompt text prevents access to secrets.” | Host identity, tool allowlists and filesystem boundaries enforce access. Prompt text is supplementary. |
| “No token usage means the model was free.” | Token usage was not reported by this custom executor; Foundry calls can still incur usage. |
| “A past pass proves today’s run.” | Model behavior and service availability vary. Use a fresh report or label prior evidence. |

## Demo recovery matrix

| Problem | Action |
|---|---|
| ADO item lookup fails | Confirm the corporate identity, organization, project and item ID. Use another approved synthetic item if appropriate. |
| Foundry sign-in or request fails | Stop retries, read the API error, verify tenant/deployment/network, and switch to clearly labelled prior evidence if needed. |
| Agent response fails schema validation | Preserve sanitized error evidence and show the workflow halts. Do not manually edit the response to proceed. |
| Build/test command fails | Record command and exit code. Explain why later approvals should not be claimed complete. |
| API restarted during a workflow | Preparation was in memory and is lost. Start a new workflow and redo review/approval. |
| Session time is running out | Keep the five activity order; reduce open discussion and use prior artifacts with their original timestamps. |

## Final evidence review

Before closing, verify the session folder contains:
- Fresh Vally run timestamp and three scenario verdicts, or a clear statement that Foundry was unavailable.
- One human observation per evaluation scenario.
- Workflow ID and transition history.
- Build/test command outputs and exit status.
- Code, adversarial and security review reports.
- No credentials, device codes, customer data or unredacted secrets.

The final recap should state what was validated, what failed or remains uncertain, and what is only a proposed next step.
