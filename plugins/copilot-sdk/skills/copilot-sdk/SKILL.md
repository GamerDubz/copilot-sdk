---
name: copilot-sdk
description: "Use the Microsoft Copilot SDK to embed Copilot agentic workflows in Node.js/TypeScript, Python, Go, .NET, Java, or Rust. Apply when installing packages, starting CopilotClient/Client, creating sessions, choosing coding-agent vs empty mode, or locating language READMEs and docs/getting-started.md."
---

# Microsoft Copilot SDK

The SDK is the programmable interface for the Copilot harness. Your app creates a
client, opens a session, and sends prompts; the native Copilot runtime plans,
calls tools, and edits files. Default hosting is **in-process** over JSON-RPC
(C ABI). You can also spawn a child runtime or attach to `copilot-runtime --server`.

Every client requires an explicit **mode**:

- `coding-agent` — CLI-like tools and defaults (getting-started examples use this).
- `empty` — multi-user / server hosts that opt into each feature; see `docs/setup/multi-tenancy.md`.

Do not invent package names. Use the installs below. Prefer latest published
versions from the registry named in each language README.

## Install

| Language | Install | Runtime note |
| --- | --- | --- |
| Node.js / TypeScript | `npm install @microsoft/copilot-sdk` | Platform optional package supplies the runtime; or set `COPILOT_CLI_PATH`. |
| Python | `pip install microsoft-copilot-sdk` then `python -m copilot download-runtime --in-process` | Downloads the native runtime. |
| Go | `go get github.com/microsoft/copilot-sdk/go/v2` then `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` and `go tool bundler` | Does **not** find CLI on `PATH`; embed with bundler or set `COPILOT_CLI_PATH`. |
| .NET | `dotnet add package Microsoft.Copilot.SDK` | Package acquires the pinned runtime for the build RID. |
| Java | Maven/Gradle `com.microsoft:copilot-sdk` **and** `com.microsoft:copilot-sdk-runtime` with a platform classifier (e.g. `linux-x64`) | Classifier must match the deployment OS/arch. |
| Rust | `cargo add copilot-sdk` (default features bundle in-process runtime); examples often add `--features derive` | Needs Tokio for async examples. |

A separate Copilot CLI install is not required for normal in-process use. CLI
login is one way to store GitHub credentials the SDK can reuse.

## First session (from `docs/getting-started.md`)

### Node.js / TypeScript

```typescript
import { CopilotClient } from "@microsoft/copilot-sdk";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({ model: "auto" });

const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
console.log(response?.data.content);

await client.stop();
process.exit(0);
```

### Python

```python
import asyncio
from copilot import CopilotClient
from copilot.session import PermissionHandler
from copilot.session_events import AssistantMessageData


async def main():
    client = CopilotClient(mode="coding-agent")
    await client.start()

    session = await client.create_session(
        model="auto", permissions={"on_request": PermissionHandler.approve_all}
    )
    response = await session.send_and_wait("What is 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

### Go

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	copilot "github.com/microsoft/copilot-sdk/go/v2"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
	if err := client.Start(ctx); err != nil {
		log.Fatal(err)
	}
	defer client.Stop()

	session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
		Model: "auto",
	})
	if err != nil {
		log.Fatal(err)
	}

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{
		Prompt: "What is 2 + 2?",
	})
	if err != nil {
		log.Fatal(err)
	}

	if d, ok := response.Data.(*copilot.AssistantMessageData); ok {
		fmt.Println(d.Content)
	}
	os.Exit(0)
}
```

### .NET

```csharp
using Microsoft.Copilot;

await using var client = new CopilotClient(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent });
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "auto",
    Permissions = new SessionPermissionOptions
    {
        OnRequest = PermissionHandler.ApproveAll
    }
});
var response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "What is 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

### Java

```java
import com.microsoft.copilot.CopilotClient;
import com.microsoft.copilot.rpc.*;

try (var client = new CopilotClient(new CopilotClientOptions().setMode(CopilotClientMode.CODING_AGENT))) {
    client.start().get();

    var session = client
            .createSession(new CreateSessionOptions()
                    .setModel("auto")
                    .setPermissions(new SessionPermissionOptions()
                            .setOnRequest(PermissionHandler.APPROVE_ALL)))
            .get();

    var response = session
            .sendAndWait(new MessageOptions().setPrompt("What is 2 + 2?"))
            .get();

            System.out.println(response.getData().content());
}
```


### Rust

```rust
use std::sync::Arc;
use std::time::Duration;

use copilot_sdk::handler::ApproveAllHandler;
use copilot_sdk::{Client, ClientOptions, MessageOptions, CreateSessionOptions};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::start(ClientOptions::new(copilot_sdk::ClientMode::CodingAgent)).await?;
    let session = client
        .create_session(
            CreateSessionOptions::default().with_permissions(|permissions| {
                permissions.with_on_request(Arc::new(ApproveAllHandler))
            }),
        )
        .await?;

    let response = session
        .send_and_wait(
            MessageOptions::new("What is 2 + 2?").with_wait_timeout(Duration::from_secs(120)),
        )
        .await?;

    if let Some(event) = response {
        if let Some(content) = event.data.get("content").and_then(|value| value.as_str()) {
            println!("{content}");
        }
    }

    session.disconnect().await?;
    client.stop().await?;
    Ok(())
}
```

## Runtime connections

Default is in-process. Alternatives (names vary slightly by language; TypeScript/Java
expose `RuntimeConnection` factories):

- Spawned stdio / TCP child process for crash isolation.
- TCP attach to a standalone `copilot-runtime --server`.

See `docs/setup/in-process-runtime.md`, `docs/setup/bundled-cli.md`, and
`docs/getting-started.md` (“Connecting to a standalone runtime server”).

## Where to read next in this repo

- Tutorial: `docs/getting-started.md`
- Auth / BYOK: skill `copilot-sdk-auth`, `docs/auth/`
- Streaming, tools, permissions: skill `copilot-sdk-tools`, `docs/features/`
- Language APIs: `nodejs/README.md`, `python/README.md`, `go/README.md`,
  `dotnet/README.md`, `java/README.md`, `rust/README.md`
- Cookbook (external): `github/awesome-copilot` → `cookbook/copilot-sdk`
