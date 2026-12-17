# 03 — Tool boundary and security lab

## Objective
Inspect how the local agent constrains tool access. Then perform a security review of the boundary rather than expanding the agent's permissions.

## 1. Inspect the tool implementation
Open `src/OrderRefund.Agent/ReadOnlyRepositoryTools.cs`.

Identify the controls in `ResolveSafePath`:
- Reject blank paths.
- Reject rooted paths.
- Resolve the combined path to a full path.
- Ensure the resolved path remains under the repository root.
- Reject parent-directory traversal segments.

Inspect `RunTestsAsync`:
- The command is fixed to `dotnet test OrderRefund.Api.sln --no-restore`.
- The working directory is the repository root.
- Standard output and error are captured.
- The process exit code is returned to the caller.

Discuss why passing arbitrary model-generated command strings to a shell would materially increase risk.

## 2. Threat-model the tools
Complete a small table in your notes:

| Threat | Example | Control | Residual risk |
|---|---|---|---|
| Path traversal | `../../secrets.txt` | Rooted/traversal rejection and canonical path check | Symlink and platform-specific edge cases require explicit testing |
| Prompt injection | Malicious instruction inside README/issue | Treat retrieved content as data, not policy | Model may still be influenced; constrain tools and validate outputs |
| Command injection | Model asks to run arbitrary shell text | Fixed command and argument list | Process execution still needs timeout/resource limits |
| Excessive agency | Agent tries to edit or deploy | No write/deploy tools exposed | Human must verify any manually applied change |
| Data leakage | Secret included in report or prompt | Data minimization and secret hygiene | Review outputs and logging destinations |

## 3. Use Copilot as a reviewer
In VS Code, ask Copilot Chat (Agent or Chat mode) to review the file. Do not ask it to change the implementation.

Prompt:

```text
Review src/OrderRefund.Agent/ReadOnlyRepositoryTools.cs as a security reviewer.
Do not modify files. Identify:
1. The exact trust boundary and allowed operations.
2. Path traversal and symlink risks, including cross-platform path behaviour.
3. Process execution risks, including timeout, resource exhaustion and output size.
4. Whether model-controlled input can influence executable names, arguments or working directory.
5. Tests needed to prove the controls.
For each finding, give severity, evidence (file and method), exploit preconditions, impact, and a concrete mitigation. Separate confirmed findings from questions requiring runtime verification.
```

## 4. Verify, do not accept a review blindly
Ask for a test plan, then inspect the proposed test cases. Useful cases include blank path, rooted path, parent traversal, a valid in-repository file, missing file, test process non-zero exit and excessive output. Do not run destructive payloads or point the agent at real secrets.

If you implement additional tests, do so on a disposable branch and run the full test suite. Do not weaken the path checks just to make a test pass.

## 5. Leadership checkpoint
Record:
- Which tools are read-only?
- Which operations are intentionally unavailable?
- What additional controls would be mandatory before enabling write tools?
- Who owns exception approval and audit review?

A production-grade runner should additionally consider explicit command allow-lists, process timeouts, cancellation, output truncation, resource limits, identity/authorization, structured audit events and isolation.
