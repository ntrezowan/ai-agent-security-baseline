[DRAFT]

# AI Agent Security Baseline

Security settings for running AI agents on Kubernetes. The example is an incident agent that reads logs, finds the problem, and opens a pull request with a fix. A person reviews and merges it.

An AI agent can be tricked by text it reads, such as a fake instruction inside a log line. These files do not stop that. They limit what a tricked agent can do.

```mermaid
flowchart LR
  person[Engineer] -->|Keycloak sign-in| gateway
  subgraph cluster[Kubernetes cluster]
    agent[Agent in a gVisor sandbox] -->|10-minute token| gateway[Agent gateway]
    gateway --> k8s[Kubernetes tools, read-only]
    gateway --> logs[Logs and alerts]
  end
  gateway --> github[GitHub, pull requests only]
  gateway --> model[AI model]
```

## What is in here

- `namespaces.yaml` - separate areas for the gateway, the tool servers, and the agents
- `gateway` - the only door between agents, tools, and the AI model
- `identity` - agents sign in with short-lived Kubernetes tokens, and people sign in through Keycloak
- `tool-access` - which tools can be used, usage limits, and a filter that hides keys and tokens from the model
- `tool-servers` - a Kubernetes tool server that can only read one namespace, and never Secrets
- `sandbox` - an isolated gVisor sandbox for each agent, and a policy that blocks any pod without one
- `network` - agents can only reach the gateway, and have no internet or DNS
- `monitoring` - a log of every tool call, alerts, and Falco rules for the Kubernetes audit log
- `emergency` - one policy that blocks everything at the gateway

[threat-map.md](threat-map.md) matches these files to the OWASP Top 10 for Agentic Applications and says what is not covered.

## If an agent is tricked

| It tries to | What stops it |
| --- | --- |
| Read a Secret | The tool server has no permission to read Secrets |
| Delete something in the cluster | Only read tools are allowed, and the account is read-only |
| Send data to another website | The sandbox can only reach the gateway |
| Steal a password or API key | The gateway holds them, not the agent |
| Merge its own change | The merge tool is not allowed, and a person must approve |

## Before you use it

Built for:

- agentgateway 1.8.1 and Gateway API 1.7.0
- agent-sandbox 1.0.15, with its extensions
- Nodes with gVisor installed
- cert-manager, External Secrets Operator, Prometheus Operator, Falco with the `k8saudit` plugin, and an OpenTelemetry collector
- A network plugin that enforces NetworkPolicy

Store two values in AWS Secrets Manager. `gateway/external-secrets.yaml` loads them for the gateway, so they are never in Git.

- `example/agent-gateway/model-api-key` - the API key for the AI model
- `example/agent-gateway/github-token` - a GitHub token limited to one repository, with access to contents and pull requests only

Protect the main branch of that repository, so every change needs approval from a person.

All names, addresses, and image digests are examples. Replace them with your own.

## Emergency stop

Block all agents and people at the gateway, then remove the running agents:

```bash
kubectl apply -f emergency/block-all.yaml
kubectl delete sandboxclaims --all -n agents
```

Allow traffic again:

```bash
kubectl delete -f emergency/block-all.yaml
```
