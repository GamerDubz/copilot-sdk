---
name: copilot-sdk-tools
description: "Implement Copilot SDK sessions with streaming events, permission handlers, and custom tools (defineTool / define_tool / DefineTool / CopilotTool.DefineTool / ToolDefinition.create). Use when adding tools, approving permissions, enabling streaming, or pointing to MCP, hooks, and custom agents docs."
---

# Sessions, streaming, permissions, and tools

Ground truth: `docs/getting-started.md` (steps 3–5), `docs/features/streaming-events.md`,
`docs/features/changing-tools.md`, `docs/features/mcp.md`, `docs/features/hooks.md`,
`docs/features/custom-agents.md`.

## Permissions

Tool execution is gated by each SDK’s permission handler. Getting-started samples
often use approve-all for demos:

| Language | Approve-all |
| --- | --- |
| TypeScript | Import `approveAll` from `@microsoft/copilot-sdk` and pass `permissions: { onRequest: approveAll }` when setting an explicit handler; getting-started step 2 omits a handler |
| Python | `permissions={"on_request": PermissionHandler.approve_all}` |
| Go | omit or supply `Permissions` / handlers per `go/README.md` |
| .NET | `OnRequest = PermissionHandler.ApproveAll` |
| Java | `PermissionHandler.APPROVE_ALL` |
| Rust | `ApproveAllHandler` via `with_on_request` |

Production hosts should implement real approval UX; do not copy approve-all blindly.

## Streaming

Enable session event streaming, then subscribe:

- TypeScript: `events: { streaming: true }`, `session.on("assistant.message_delta", …)`, `session.on("session.idle", …)`
- Python: `events={"streaming": True}`, `session.on(handler)` checking `SessionEventType.ASSISTANT_MESSAGE_DELTA` / `SESSION_IDLE`
- Go: set streaming on create options; consume the session event channel (see getting-started)
- .NET: `Events = new SessionEventOptions { Streaming = true }`, `session.On<AssistantMessageDeltaEvent>(…)`
- Java: set streaming on `CreateSessionOptions`; listen for delta / idle events
- Rust: `config.events.streaming = Some(true)`; `session.subscribe()` and match `"assistant.message_delta"`

Delta field names: TypeScript/JSON-style `deltaContent`; Python `delta_content`;
event type strings use dotted names like `assistant.message_delta`.

## Custom tools

Register tools on the session `tools.definitions` (or language equivalent). Handlers
return JSON-serializable results the model can read.

### TypeScript — `defineTool`

```typescript
import { CopilotClient, defineTool } from "@microsoft/copilot-sdk";

const getWeather = defineTool("get_weather", {
    description: "Get the current weather for a city",
    parameters: {
        type: "object",
        properties: {
            city: { type: "string", description: "The city name" },
        },
        required: ["city"],
    },
    handler: async (args: { city: string }) => {
        return { city: args.city, temperature: "62°F", condition: "cloudy" };
    },
});

const session = await client.createSession({
    model: "auto",
    events: { streaming: true },
    tools: { definitions: [getWeather] },
});
```

### Python — `@define_tool` + Pydantic params

```python
from copilot.tools import define_tool
from pydantic import BaseModel, Field

class GetWeatherParams(BaseModel):
    city: str = Field(description="The name of the city to get weather for")

@define_tool(description="Get the current weather for a city")
async def get_weather(params: GetWeatherParams) -> dict:
    return {"city": params.city, "temperature": "62°F", "condition": "cloudy"}

session = await client.create_session(
    model="auto",
    permissions={"on_request": PermissionHandler.approve_all},
    events={"streaming": True},
    tools={"definitions": [get_weather]},
)
```

### Go — `copilot.DefineTool`

Pass a typed params struct and handler `(params, inv) (result, error)`. Attach via
`CreateSessionOptions` tool definitions as in `docs/getting-started.md` step 4.

### .NET — `CopilotTool.DefineTool`

```csharp
var getWeather = CopilotTool.DefineTool(([Description("The city name")] string city) =>
{
    return new { city, temperature = "62°F", condition = "cloudy" };
});
// SessionToolOptions.Definitions = [getWeather]
```

### Java — `ToolDefinition.create`

```java
var getWeather = ToolDefinition.create(
        "get_weather",
        "Get the current weather for a city",
        Map.of(
                "type", "object",
                "properties", Map.of("city", Map.of("type", "string", "description", "The city name")),
                "required", List.of("city")),
        invocation -> {
            var city = (String) invocation.getArguments().get("city");
            return Map.of("city", city, "temperature", "62°F", "condition", "cloudy");
        });
```

### Rust — `define_tool` + `JsonSchema` params

```rust
use copilot_sdk::tool::{define_tool, JsonSchema};
use copilot_sdk::ToolResult;
use serde::Deserialize;

#[derive(Deserialize, JsonSchema)]
struct GetWeatherParams {
    city: String,
}

let tools = vec![define_tool(
    "get_weather",
    "Get the current weather for a city",
    |_inv, params: GetWeatherParams| async move {
        Ok(ToolResult::Text(format!("{}: 62°F and cloudy", params.city)))
    },
)];
// create_session(config.with_tools(|options| options.with_definitions(tools))...)
```

## Related SDK features (docs only)

Do not invent APIs. Point to:

- MCP servers: `docs/features/mcp.md` (runtime tool names often `<server-key>-<tool-name>`)
- Hooks: `docs/features/hooks.md`, `docs/hooks/`
- Custom agents / fleet mode: `docs/features/custom-agents.md`, `docs/features/fleet-mode.md`
- Skills / plugin directories loaded **by** the Copilot runtime: `docs/features/skills.md`,
  `docs/features/plugin-directories.md`
- Live tool replacement: `docs/features/changing-tools.md`
