# Threat map

How this repository covers the OWASP Top 10 for Agentic Applications.

| Risk | What helps here | What is not covered |
| --- | --- | --- |
| ASI01 Agent Goal Hijack | `tool-access` and `network` limit what a tricked agent can do | Nothing here stops the trick itself |
| ASI02 Tool Misuse and Exploitation | `tool-access` allows only listed tools, one repository, and `agent/` branches | An allowed tool can still be used badly |
| ASI03 Identity and Privilege Abuse | `identity` uses 10-minute tokens that each work on one path. `tool-servers` is read-only | A stolen token works until it expires, but only from a network that can reach the gateway |
| ASI04 Agentic Supply Chain Vulnerabilities | `sandbox` and `tool-servers` pin images by digest | Image signatures are not checked. The GitHub tool server is run by GitHub |
| ASI05 Unexpected Code Execution | `sandbox` runs agents in gVisor, without root, on a read-only disk | A gVisor bug could still allow an escape |
| ASI06 Memory and Context Poisoning | `sandbox` gives each incident a new agent with no saved memory | Bad text in logs or files is still read |
| ASI07 Insecure Inter-Agent Communication | `network` blocks agents from talking to each other | Not designed for teams of agents |
| ASI08 Cascading Failures | `tool-access` limits calls and tokens. `sandbox` limits CPU, memory, and pods | Limits are counted on each gateway pod, not in total |
| ASI09 Human-Agent Trust Exploitation | Changes are pull requests that a person approves | The person can still approve a bad change |
| ASI10 Rogue Agents | `monitoring` raises alerts, and `emergency` blocks everything | A person must decide to use the emergency stop |

## Other limits

- Anything the agent is allowed to read is sent to the AI model.
- The secrets filter only knows common key formats.
- A tricked agent could still put private data in a pull request, in the one repository it can use.
