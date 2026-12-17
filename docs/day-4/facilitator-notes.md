# Day 4 — Facilitator Notes

## Session intent

Show evidence from the solution and let participants inspect its architecture, specification controls, evaluation results and end-to-end behavior. Focus on what runs, what is validated and where a human must decide.

The requested order is **1 → 4 → 2 → 3 → 5** from the original plan. The participant-guide sequence maps this to files 01–05. There is no capstone segment.

## Six-hour pacing

| Guide | Original activity | Suggested time | Emphasis |
|---|---:|---:|---|
| 01 Architecture walkthrough | 1 | 45 min | Bounded agents, deterministic state, identities and trust boundaries. |
| 02 Spec-driven workflow | 4 | 60 min | Requirement/impact evidence and human specification gate. |
| 03 Agent evaluations | 2 | 60 min | Three Requirement Agent scenarios and Vally report. |
| 04 End-to-end validation | 3 | 120 min | ADO → agents → approvals → checks/reviews → readiness. |
| 05 CI/CD readiness | 5 | 30 min | Explain the path and what remains unconfigured. |
| Breaks/lunch | — | 45 min | Adjust around the cohort. |

## Preflight checklist

- Open the implementation checkout at <code>C:\Investec\Investec-Agentic-SDLC</code>.
- Confirm .NET 10, Node.js 22.15+, npm and network connectivity.
- Check local Foundry endpoint/deployment configuration without displaying credentials.
- Verify access to the correct ADO and Foundry tenants.
- Confirm work item 3 is available and suitable, or choose a synthetic alternative.
- Start the local API and verify the UI opens.
- Run the Requirement Agent evaluation once; save a fresh report.
- Keep an alternate path ready: inspect labelled prior trial artifacts or deterministic unit-test evidence if Foundry is unavailable.
- Close tabs and terminals showing device codes or tokens before screen sharing.

## Talk track

1. **Architecture:** “The C# orchestrator owns order and state. Agents return bounded structured outputs. Human decisions authorize transitions.”
2. **Spec-driven workflow:** show requirement and impact JSON. The Blazor page currently starts and polls; use API routes to exercise the gates.
3. **Evaluation:** show three synthetic Requirement Agent cases. The current local suite's last run passed 3/3; report the fresh class run, including failures.
4. **End-to-end:** demonstrate gate enforcement, then inspect test evidence and all three specialized reviews before delivery approval.
5. **CI/CD:** explain read-only CI first. No pipeline is configured; current DeviceCodeCredential is interactive, so unattended Foundry calls and deployment are not ready.

## Claims to avoid

- Do not call the three-case Requirement Agent evaluation a full six-agent evaluation.
- Do not say the developer patch was tested: configured checks run on the current workspace and do not apply the proposal.
- Do not say a PR was opened, code merged or the app deployed; final state is <code>ReadyForPullRequest</code>.
- Do not say approval buttons exist in the Blazor page; API routes perform the human decisions today.
- Do not interpret zero Vally token counts as zero usage; the custom executor does not report provider token usage.
- Do not present a previous run as current class evidence.
- Do not expose raw work-item content, credentials, device codes or secrets in screenshots/artifacts.

## Demo recovery

| Issue | Recovery |
|---|---|
| ADO retrieval fails | Verify DevOps identity, organization/project and item ID; use an approved synthetic item. |
| Foundry call fails | Stop new calls; check tenant, deployment and network. Use prior output only when labelled prior evidence. |
| Agent output fails schema validation | Capture the sanitized error and show that the workflow stops; do not edit results to appear successful. |
| Test runner fails | Capture command and exit code; do not claim later review/approval stages completed. |
| API restarts mid-workflow | Preparation is in memory. Start a new workflow and redo the approval gate. |
| Time runs short | Preserve the requested activity order; shorten discussion and label prior artifacts clearly. |

## Evidence handling

Save the fresh Vally report, workflow transition history, test output and review results in the designated private training workspace. Use synthetic data only. Never commit credentials, device codes, customer information, production logs or secrets into this public guide repository.
