# Chat Participants

This extension adds the following chat participants to GitHub Copilot:

## @gemini

Google Gemini AI Assistant integration.

**Usage:**
```
@gemini <your query here>
```

## @claude

Anthropic Claude AI Assistant integration.

**Usage:**
```
@claude <your query here>
```

## @codex

OpenAI Codex AI Assistant integration.

**Usage:**
```
@codex <your query here>
```

> **Note**: Since Gemini, Claude, and Codex are used directly as CLIs, Copilot's request processing is not used.

## How It Works

When you mention a chat participant (e.g., `@gemini`), the extension:

1. Spawns the corresponding CLI process
2. Passes your query to the CLI
3. Streams the response back to the Copilot Chat interface

This allows you to leverage the full power of these CLI tools while staying within the VS Code environment.

## Available Commands

Each chat participant supports several [[Slash Commands]]:

| Command | Description |
|---------|-------------|
| `/doctor` | Check CLI installation status |
| `/session` | Display current session ID |
| `/handoff` | Open interactive CLI terminal |
| `/passAgent` | Pass Custom Agent instructions |

## Related

- [[Slash Commands]] - Detailed command documentation
- [[Configuration]] - Configure models and tools
