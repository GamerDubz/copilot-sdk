# Microsoft Copilot SDK agent plugin

Shared skills for coding agents that help applications embed Copilot through the
Microsoft Copilot SDK (Node.js/TypeScript, Python, Go, .NET, Java, and Rust).

The skills summarize install commands, client startup, authentication, sessions,
streaming, and custom tools from this repository's docs. Prefer the language
README under `nodejs/`, `python/`, `go/`, `dotnet/`, `java/`, or `rust/`, and
`docs/getting-started.md`, when behavior is unclear.

## Install from the marketplace

Claude Code:

```sh
claude plugin marketplace add microsoft/copilot-sdk
claude plugin install copilot-sdk@copilot-sdk
```

Codex: add `microsoft/copilot-sdk` as a marketplace and enable `copilot-sdk@copilot-sdk`.
