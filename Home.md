# Copilot CLI Agents

Copilot extension for integrating multiple Code Agent CLIs directly into VS Code Copilot Chat.

![Introduction](docs/introduction.gif)

## Overview

GitHub Copilot provides a highly structured and well-integrated development experience, offering fine-grained control for Agent Coding. However, as a product specialized for coding, its underlying models often come with restricted Context Windows.

On the other hand, pure models like Gemini and Claude (such as Sonnet 4.5 with its 1M context window) provide extensive context capabilities. Switching contexts or applications to leverage these large-context models creates unnecessary friction.

**This extension bridges the gap**, allowing developers to utilize these powerful CLIs without leaving the VS Code Copilot Agent environment.

## Key Features

- **@gemini**: Google Gemini AI Assistant integration
- **@claude**: Anthropic Claude AI Assistant integration
- **@codex**: OpenAI Codex AI Assistant integration
- **Slash Commands**: `/doctor`, `/session`, `/handoff`, `/passAgent`
- **Scaffold Command**: Create recommended project structure
- **Configurable Models & Tools**: Fine-tune each agent's behavior

## Quick Links

- [[Installation]]
- [[Chat Participants]]
- [[Slash Commands]]
- [[Commands]]
- [[Configuration]]

## Important Notes

1. **Context Attachment**: Even if you use GitHub Copilot's 'Add Context' feature, it is not attached.
   > This is intended to use the CLI cleanly without polluting its own features. If you wish to perform advanced tasks, please use the CLI directly after restoring the session.

2. **Working Directory**: The working directory for all CLIs is the open path in VS Code.
   > This allows you to purely utilize the instruction files and capabilities within the project.

3. **Write Operations**: Write operation tools are not provided for the CLI.
   > If you need advanced operations (e.g., write operations), use the [[Slash Commands#handoff|Handoff]] feature.
