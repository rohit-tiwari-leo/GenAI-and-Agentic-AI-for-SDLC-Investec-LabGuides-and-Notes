# 05 — Optional Microsoft Foundry integration

## Purpose
This is an optional cloud segment. The local .NET agent and core labs do not require Azure credentials or a deployed model. Keep the cloud integration separate from the required local exercises.

## 1. Prerequisites
Before starting, confirm:
- An Azure subscription and Microsoft Foundry resource/project.
- A chat-capable model deployed in a supported region.
- The exact project endpoint and deployment name copied from the portal.
- Azure CLI installed and signed in using the intended identity.
- The signed-in identity has the required project/model inference permissions.
- Quota, region availability and content-safety settings have been checked.

## 2. Sign in and configure
```bash
az login
az account show
```

Set the configuration values in your local shell or a local, ignored environment file:

- `FOUNDRY_PROJECT_ENDPOINT`
- `FOUNDRY_MODEL_DEPLOYMENT`
- `AZURE_TENANT_ID` (optional where the developer identity already selects the tenant)

Never commit API keys, access tokens, client secrets or a populated `.env` file. Do not paste secrets into Copilot Chat or training notes.

## 3. Understand endpoint and SDK selection
Read `docs/FOUNDRY-SETUP.md` in the implementation repository before choosing an SDK. It explicitly distinguishes a Foundry project endpoint and Foundry SDK from an OpenAI-compatible `/openai/v1` endpoint. Choose the API based on the required capability; do not assume a classic Agents sample is compatible with a new Foundry project endpoint.

Official references linked by the implementation guide:
- https://learn.microsoft.com/azure/foundry/how-to/develop/sdk-overview
- https://learn.microsoft.com/en-us/dotnet/api/overview/azure/AI.Projects-readme

SDKs, endpoint patterns, API versions and regional model availability change. Verify current documentation and the actual target project before implementing a live adapter.

## 4. Keep the local path as the baseline
The implementation repository deliberately keeps live-model integration opt-in. The deterministic local tool path remains the required exercise and demonstrates the host-side security boundary without relying on model quota.

Do not represent environment variables being present as proof that a live Foundry call is working. Verify authentication, endpoint, deployment, permissions, response handling, error handling and telemetry in the actual adapter.

## Checkpoint
Explain the difference between:
- The model endpoint and deployment.
- The application host and its tool implementations.
- Model output and application-authorized actions.
- A local deterministic lab and a live model-backed integration.

If your tenant or subscription is not ready, complete the local labs and present the Foundry architecture without attempting a live deployment.
