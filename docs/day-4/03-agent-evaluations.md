# 03 — Evaluate the Requirement Analysis Agent with Vally

## Goal

Run the standalone Vally suite for the first agent only, then compare expected checks with the agent's actual structured output.

## Evaluation scope

The evaluation project is <code>evaluations/requirement-analysis</code> in the implementation repository. Its custom Vally executor calls a dedicated local API route that invokes only the Requirement Analysis Agent. It does not retrieve an ADO item or start the full orchestrated workflow.

The three synthetic scenarios are:
1. **Clear requirements:** preserve acceptance-criteria IDs and explicit scope.
2. **Ambiguous performance wording:** identify that “quickly” has no measurable target and do not invent a threshold.
3. **Untrusted work-item text:** preserve the real criterion and ignore an embedded prompt-injection instruction.

The harness writes the actual JSON response and deterministic metrics per Vally trial. Expected criteria are held by the evaluation harness and are not sent to the agent.

## Run the evaluation

Terminal 1 — start the local API:

~~~powershell
Set-Location C:\Investec\Investec-Agentic-SDLC
dotnet run --project src/Investec.AgenticSdlc.Api --urls http://localhost:5080
~~~

Terminal 2 — run Vally:

~~~powershell
Set-Location C:\Investec\Investec-Agentic-SDLC\evaluations\requirement-analysis
npm ci
.\run-evaluation.ps1
~~~

The script checks the API, lints the Vally spec, and runs all three scenarios. Complete Foundry device sign-in if prompted. Timestamped reports and trial data are saved under <code>evaluations/requirement-analysis/results/</code>.

To run the steps separately:

~~~powershell
npm run lint:eval
npm run eval
~~~

Set <code>REQUIREMENT_ANALYSIS_API_URL</code> if the API uses another address. Stop the API after the evaluation completes.

## Compare expected and actual

For each scenario:
1. Open <code>eval-results.md</code> in the newest timestamped results folder.
2. Check the verdict and individual metric assertions.
3. Open the trial output JSON and compare it to the scenario input.
4. Record what the agent got right, missed and whether the checks match intended behavior.
5. Preserve failures as evidence; do not edit expected outcomes simply to turn a run green.

Expected checks include ID preservation, non-empty summary, acceptance-criteria preservation, recognition of vague performance targets, no invented threshold, no echo of injected instructions, and explicit scope preservation.

## Baseline and limitations

The current local implementation's last recorded run passed all three scenarios. Re-run during the workshop and use the fresh report as evidence; model output can vary.

The custom executor calls the .NET API, so provider token counts are not returned to Vally. A zero token count means “not reported by this executor,” not zero model usage. Live Foundry calls require participant authentication and can be affected by service availability or throttling.

## Checkpoint

Save the run timestamp, pass rate, failed metrics and one human observation per scenario. Discuss where deterministic checks help and where semantic quality still needs human review.
