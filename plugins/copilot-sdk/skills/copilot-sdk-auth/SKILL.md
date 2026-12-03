---
name: copilot-sdk-auth
description: "Configure Microsoft Copilot SDK authentication: GitHub signed-in user, OAuth app tokens, COPILOT_GITHUB_TOKEN/GH_TOKEN/GITHUB_TOKEN, server-to-server tokens, and BYOK inference providers. Use when wiring credentials, disabling CAPI, or setting per-session gitHubToken for multi-tenant hosts."
---

# Copilot SDK authentication

Ground truth: `docs/auth/README.md`, `docs/auth/authenticate.md`, `docs/auth/byok.md`,
`docs/auth/server-to-server-tokens.md`.

A GitHub Copilot subscription is required unless you use **BYOK**. BYOK is
key-based only (no Entra ID / managed identity for inference keys).

## Priority (when several credentials exist)

1. Explicit SDK token
2. Direct Copilot API environment authentication
3. Environment variable GitHub tokens
4. Stored Copilot CLI credentials
5. GitHub CLI credentials

Details and edge cases: `docs/auth/authenticate.md#authentication-priority`.

For multi-user / server (`empty`) mode, pass a **per-session** `gitHubToken` so
each session has the correct GitHub identity (`docs/setup/multi-tenancy.md`).

## Methods

| Method | When | Subscription |
| --- | --- | --- |
| GitHub signed-in user | Interactive; `copilot` CLI login stores keychain creds; SDK picks them up by default | Yes |
| GitHub OAuth App | Your app passes the user token into the SDK | Yes |
| Environment variables | `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN` | Yes |
| Server-to-server | GitHub Actions / App installation tokens; org-attributed automation | Org policy; see server-to-server doc |
| BYOK | Own provider API keys; no GitHub inference | No Copilot subscription required for inference |

### Default client (signed-in user)

TypeScript: `new CopilotClient({ mode: "coding-agent" })`  
Python: `CopilotClient(mode="coding-agent")` then `await client.start()`  
Go: `copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})`  
.NET: `new CopilotClient(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent })`  
Java: `new CopilotClient(new CopilotClientOptions().setMode(CopilotClientMode.CODING_AGENT))`  
Rust: `Client::start(ClientOptions::new(ClientMode::CodingAgent)).await?`

No extra auth fields are required when relying on stored CLI credentials.

### Environment tokens

Set one of `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN` for the process
that hosts the runtime. Prefer documenting `COPILOT_GITHUB_TOKEN` when the host
also uses `GITHUB_TOKEN` for unrelated GitHub API calls.

### BYOK (bring your own key)

Configure named `inference.providers` and select models (often `provider/id`).
Disable Copilot inference with `github.capi.enabled: false` (or language
equivalent) without stripping GitHub identity needed for other GitHub services.

Supported provider `type` values include:

- `"openai"` — OpenAI, Microsoft Foundry `/openai/v1/`, Ollama, other OpenAI-compatible
- `"azure"` — native Azure OpenAI endpoints
- `"anthropic"` — Claude
- `"google"` — Gemini Interactions API (experimental)

Python Foundry-shaped example from `docs/auth/byok.md`:

```python
session = await client.create_session(
    model="gpt-5.2-codex",
    permissions={"on_request": PermissionHandler.approve_all},
    github={"capi": {"enabled": False}},
    inference={
        "default_provider": "byok",
        "providers": [
            {
                "name": "byok",
                "type": "openai",
                "base_url": FOUNDRY_MODEL_URL,
                "wire_api": "responses",  # or "completions" for older models
                "api_key": os.environ["FOUNDRY_API_KEY"],
            }
        ],
    },
)
```

Mirror the same fields in other languages via each SDK’s session options
(`inference` / `Inference`, `github.capi`, etc.). Do not invent provider type
strings beyond the BYOK table.

## Practical rules

- Never log tokens, API keys, or connection tokens from AHP hosts.
- For organization automation, read `docs/auth/server-to-server-tokens.md` before
  assuming a user PAT is correct.
- Azure managed identity for **hosts** is covered under setup docs; it is not a
  substitute for BYOK API keys.
