# Slash Commands

Each [[Chat Participants]] supports the following slash commands.

## /doctor

Check CLI installation status and verify it's working properly.

**Usage:**
```
@gemini /doctor
@claude /doctor
@codex /doctor
```

![Doctor Command](docs/doctor.gif)

---

## /session

Display the current chat session ID for resuming conversations.

**Usage:**
```
@gemini /session
@claude /session
@codex /session
```

This is useful when you want to:
- Resume a conversation later
- Reference a specific session for debugging
- Continue the session in a terminal using `/handoff`

![Session Command](docs/session.gif)

---

## /handoff

Open an interactive CLI terminal with the current session, allowing you to continue the conversation directly in the terminal with full CLI capabilities.

**Usage:**
```
@gemini /handoff
@claude /handoff
@codex /handoff
```

**When to use:**
- When you need write operation tools
- When you want full CLI features
- When you need to perform advanced operations

![Handoff Command](docs/handoff.gif)

---

## /passAgent

Pass Custom Agent mode instructions to CLI, enabling you to leverage GitHub Copilot's Custom Agent features with external CLI models.

**Usage:**
```
@gemini /passAgent <agent-name>
```

**Note:** This command is only available for `@gemini`. Claude has built-in agent support and does not require explicit agent passing.

This allows you to use GitHub Copilot's Custom Agent definitions with the power of Gemini models.

![PassAgent Command](docs/passAgent.gif)

---

## Related

- [[Chat Participants]] - Available participants
- [[Commands]] - VS Code commands
