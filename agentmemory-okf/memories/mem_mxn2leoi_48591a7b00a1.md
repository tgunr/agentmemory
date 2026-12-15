---
type: Fact
title: # Install BetterTouchTool MCP Server

source: hermes
session_id: 20260626_051307
description: # Install BetterTouchTool MCP Server

source: hermes
session_id: 20260626_051307_ac87f8
resource: hermes://session/20260626_051307_ac87f8

# Conversation

- **Session ID:** `20260626_051307_ac87f8`
- 
resource: agentmemory://memory/mem_mxn2leoi_48591a7b00a1
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:25.593Z
source: agentmemory
strength: 7
---
# Content

# Install BetterTouchTool MCP Server

source: hermes
session_id: 20260626_051307_ac87f8
resource: hermes://session/20260626_051307_ac87f8

# Conversation

- **Session ID:** `20260626_051307_ac87f8`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-26T10:13:11Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 8
- **CWD:** `/Volumes/davec`
- **Tokens:** 24 in / 637 out
- **Est. cost:** $0.0181

---

### 👤 User — 2026-06-26T10:13:11Z

install a mcp server for BwtterTouchTool that uses URL http://127.0.0.1:64832/mcp

### 🤖 Assistant — 2026-06-26T10:13:39Z

<details><summary>Reasoning</summary>

The user wants to install an MCP server for BetterTouchTool (they typed "BwtterTouchTool" but clearly mean BetterTouchTool) that uses the URL http://127.0.0.1:64832/mcp.

This is about configuring Hermes Agent - specifically adding an MCP server. I should load the `hermes-agent` skill first to get the correct configuration approach.

Let me also check the `mcp-router-guide` skill since it's about MCP configuration.

Actually, let me load the hermes-agent skill since this is about configuring Hermes itself.


</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-06-26T10:13:39Z

<details><summary>Reasoning</summary>

The user wants to add an MCP server for BetterTouchTool with URL http://127.0.0.1:64832/mcp. From the skill, I can see the command is:

```
hermes mcp add NAME --url URL
```

Let me run that command.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes mcp add BetterTouchTool --url http://127.0.0.1:64832/mcp",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-06-26T10:13:39Z

<details><summary>Reasoning</summary>

The command ran but got cancelled because it's interactive and needed input. The connection was successful - it found 46 tools. But the "Enable all 46 tools?" prompt wasn't answered. I need to run this in a way that auto-confirms. Let me try piping "y" to it, or using a flag.

Let me check if there's a way to skip the prompts. Looking at the output, it asked about authentication (I should answer "n"), then asked to enable all tools. Let me try piping answers.

</details>

**Tool call: terminal**

```json
{
  "command": "printf 'n\\nY\\n' | hermes mcp add BetterTouchTool --url http://127.0.0.1:64832/mcp",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-06-26T10:13:39Z

<details><summary>Reasoning</summary>

Done successfully. Let me confirm the result.

</details>

Done! BetterTouchTool MCP server is installed and configured:

- **URL:** `http://127.0.0.1:64832/mcp`
- **46 tools enabled** (all of them)
- Saved to `~/.hermes/config.yaml`

Start a new session (`/new`) to pick up the tools. You'll get access to things like screenshots, background click/scroll, window control, menubar interaction, JavaScript execution, BTT assistants, persistent memory, and more.
