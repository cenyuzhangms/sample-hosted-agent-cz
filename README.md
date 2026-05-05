# cz-sample-agent

A minimal **Microsoft Foundry hosted agent** that runs as a container in your
Foundry project and serves chat completions through the
[Responses API](https://learn.microsoft.com/en-us/azure/foundry/agents/) protocol.

It is deployed end-to-end with the `azd ai agent` extension — a single command
provisions the Foundry project, container registry, model deployment, and
publishes the agent so it shows up in the Foundry portal playground.

## What's in this repo

| File / folder | Purpose |
|---|---|
| `main.py` | Agent entrypoint. Implements a `ResponsesAgentServerHost` handler that forwards each turn to a model deployment in the same Foundry project. |
| `agent.yaml` | Foundry agent manifest (`kind: hosted`, `protocols: responses`, environment variables). |
| `azure.yaml` | `azd` service definition (host `azure.ai.agent`, remote Docker build, model deployment spec, container CPU/mem). |
| `Dockerfile` | Slim Python 3.12 image. Adds the ADC egress proxy CA cert at startup so outbound HTTPS works inside the agent container. |
| `requirements.txt` | `azure-ai-agentserver-responses`, `azure-ai-projects`, `azure-identity`. |
| `infra/` | Bicep modules to provision the Foundry account/project, ACR, App Insights, Log Analytics, storage, and the role assignments AI Foundry needs. |

## Prerequisites

- **Azure subscription** with quota for the model you want to deploy (defaults to `gpt-4.1-mini`, GlobalStandard).
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az login`).
- [Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd) `azd` 1.24+.
- `azd` AI Agents extension:

  ```powershell
  azd extension install azure.ai.agents
  azd extension list
  ```

## Deploy from scratch (new Foundry project)

```powershell
azd auth login
azd init -t .         # or just run from this folder
azd up                # provisions infra/, builds container, publishes agent
```

`azd up` will:

1. Provision a new resource group with a Foundry (Cognitive Services AIServices) account, project, ACR, App Insights, Log Analytics, and storage.
2. Deploy the `gpt-4.1-mini` model into the Foundry account.
3. Remote-build the container in ACR.
4. Publish a hosted agent named **cz-sample-agent** in the Foundry project.

When it finishes, open the printed playground URL or invoke from the CLI:

```powershell
azd ai agent invoke "Hello!"
```

## Deploy into an existing Foundry project

If you already have a Foundry project and want to publish this agent into it:

```powershell
azd ai agent init -p <PROJECT_ARM_ID> -d <MODEL_DEPLOYMENT_NAME> --src .
azd deploy cz-sample-agent
```

`<PROJECT_ARM_ID>` looks like
`/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<foundry>/projects/<project>`.

> **Heads-up:** the hosted agent's per-instance managed identity is created on
> first deploy. It needs the following on your existing project, otherwise the
> first invoke will return an empty response or `agent_version_failed`:
>
> - `AcrPull` on the project's ACR (also grant to the Foundry account MI and project MI)
> - `Cognitive Services OpenAI User` on the Foundry account
> - `Cognitive Services User` on the Foundry account
> - `Storage Blob Data Contributor` on the project's storage account
>
> Get the principal id with `azd ai agent show` after the first deploy
> (`instance_identity.principalId`), grant the roles, then redeploy.

## Local iteration

You can edit the system prompt or model in `main.py`:

```python
SYSTEM_PROMPT = """You are a helpful assistant.

Be concise, accurate, and helpful."""

MODEL = os.getenv("MODEL_DEPLOYMENT_NAME") or "gpt-4.1-mini"
```

Then redeploy just the agent service (skips infra):

```powershell
azd deploy cz-sample-agent
```

Each `azd deploy` publishes a new immutable version of the agent
(`versions/N+1`) — the previous version remains queryable.

## Inspect / invoke

```powershell
azd ai agent show           # status, instance MI, current version
azd ai agent invoke "..."   # one-shot CLI invocation
azd ai agent logs           # tail container logs
```

App Insights traces are wired by the Bicep (`appinsights` connection on the
project), so you can also query container telemetry from the Foundry portal.

## Configuration

The agent reads two env vars at runtime, both injected by `azd`:

| Variable | Source | Default |
|---|---|---|
| `AZURE_AI_PROJECT_ENDPOINT` | azd env | (required) |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` / `MODEL_DEPLOYMENT_NAME` | azd env / `agent.yaml` | `gpt-4.1-mini` |

Authentication uses `DefaultAzureCredential`, which inside the Foundry
container resolves to the agent's managed identity.

## Clean up

```powershell
azd down --purge --force
```

## License

MIT.
