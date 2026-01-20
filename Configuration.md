# Configuration

This extension provides the following configuration options.

## Model Selection

Select the underlying model for each agent.

![Model Configuration](docs/models.gif)

### Available Settings

| Setting | Description | Options |
|---------|-------------|----------|
| `CCA.gemini.model` | Select the Gemini model | `gemini-3-pro-preview`, `gemini-3-flash-preview`, `gemini-2.5-pro`, `gemini-2.5-flash` |
| `CCA.claude.model` | Select the Claude model | `haiku`, `sonnet`, `opus` |
| `CCA.codex.model` | Select the Codex model | `gpt-5.2-codex`, `gpt-5.1-codex-max`, `gpt-5.1-codex-mini`, `gpt-5.2` |

## Codex Reasoning Effort

Configure the reasoning effort level for Codex CLI.

**Setting:** `CCA.codex.reasoningEffort`

**Options:**
- `low` (default)
- `medium`
- `high`
- `extra-high`

## Web Search Configuration

Enable or disable web search capability for each agent.

| Setting | Description | Default |
|---------|-------------|----------|
| `CCA.gemini.useWebSearch` | Enable web search for Gemini | `false` |
| `CCA.claude.useWebSearch` | Enable web search for Claude | `false` |
| `CCA.codex.useWebSearch` | Enable web search for Codex | `false` |

## How to Configure

1. Open VS Code Settings (Ctrl+,)
2. Search for "CCA" or "Copilot CLI Agents"
3. Modify the desired settings

Or edit your `settings.json` directly:

```json
{
  "CCA.gemini.model": "gemini-3-flash-preview",
  "CCA.claude.model": "haiku",
  "CCA.codex.model": "gpt-5.2-codex",
  "CCA.codex.reasoningEffort": "low",
  "CCA.gemini.useWebSearch": false,
  "CCA.claude.useWebSearch": false,
  "CCA.codex.useWebSearch": false
}
```

## Related

- [[Chat Participants]] - Available participants
- [[Slash Commands]] - Available commands
