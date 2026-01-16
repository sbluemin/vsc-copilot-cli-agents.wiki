# Configuration

This extension provides the following configuration options.

## Model Selection

Select the underlying model for each agent.

![Model Configuration](docs/models.gif)

### Available Settings

| Setting | Description |
|---------|-------------|
| `copilot-cli-agents.gemini.model` | Select the Gemini model to use |
| `copilot-cli-agents.claude.model` | Select the Claude model to use |

## Allowed Tools Configuration

Configure which tools each agent can use.

### Claude Allowed Tools

**Setting:** `copilot-cli-agents.claude.allowedTools`

**Default tools:**
- `WebSearch`
- `WebFetch`
- `Bash`

### Gemini Allowed Tools

**Setting:** `copilot-cli-agents.gemini.allowedTools`

**Default tools:**
- `google_web_search`
- `web_fetch`
- `run_in_shell_command`

## How to Configure

1. Open VS Code Settings (Ctrl+,)
2. Search for "Copilot CLI Agents"
3. Modify the desired settings

Or edit your `settings.json` directly:

```json
{
  "copilot-cli-agents.gemini.model": "gemini-2.5-pro",
  "copilot-cli-agents.claude.model": "claude-sonnet-4-20250514",
  "copilot-cli-agents.claude.allowedTools": ["WebSearch", "WebFetch", "Bash"],
  "copilot-cli-agents.gemini.allowedTools": ["google_web_search", "web_fetch", "run_in_shell_command"]
}
```

## Related

- [[Chat Participants]] - Available participants
- [[Slash Commands]] - Available commands
