---
type: Fact
title: # Gateway WebUI Remote Access From Windows

source: hermes
session_id: 20260624_
description: # Gateway WebUI Remote Access From Windows

source: hermes
session_id: 20260624_170006_0841f7
resource: hermes://session/20260624_170006_0841f7

# Conversation

- **Session ID:** `20260624_170006_0841
resource: agentmemory://memory/mem_mxn2l4v9_86b4b14cec36
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:11.731Z
source: agentmemory
strength: 7
---
# Content

# Gateway WebUI Remote Access From Windows

source: hermes
session_id: 20260624_170006_0841f7
resource: hermes://session/20260624_170006_0841f7

# Conversation

- **Session ID:** `20260624_170006_0841f7`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-24T22:00:10Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 14
- **CWD:** `/Volumes/davec`
- **Tokens:** 126 in / 7208 out
- **Est. cost:** $0.0978

---

### 👤 User — 2026-06-24T22:00:10Z

I need the session token of the gateway for a remote connecting from Windows

### 🤖 Assistant — 2026-06-24T22:01:09Z

<details><summary>Reasoning</summary>

The user wants to know the session token for the Hermes gateway so they can connect to it remotely from a Windows machine. Let me check the Hermes agent skill for gateway configuration details.


</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-06-24T22:01:09Z

<details><summary>Reasoning</summary>

The user is asking about the gateway session token for remote connection from Windows. This likely refers to the WebUI API server token. Let me check the remote access reference or find the token directly.

</details>

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && grep -r \"token\\|session_token\\|api_key\\|secret\" config.yaml 2>/dev/null | head -20; echo \"---\"; hermes gateway status 2>/dev/null; echo \"---\"; cat ~/.hermes/sessions/.gateway_token 2>/dev/null || echo \"no gateway token file\"; echo \"---\"; hermes config 2>/dev/null | grep -i \"token\\|auth\\|session\" | head -10",
  "timeout": 15
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent",
  "file_path": "references/remote-access-setup.md"
}
```

### 🤖 Assistant — 2026-06-24T22:01:09Z

<details><summary>Reasoning</summary>

The user is asking about the "session token" for the gateway - they want to connect from a Windows machine remotely. This could be about the WebUI, or about connecting the CLI remotely to the gateway. Let me check if there's a gateway session token or if they need the WebUI password. Let me check the WebUI config and the API server adapter config.

Actually, maybe they're asking about connecting the Hermes CLI on Windows to the gateway running on the Mac. Let me check the gateway config for any API server / token setup.

</details>

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && grep -A5 \"api_server\\|webui\\|web_server\" config.yaml 2>/dev/null | head -40; echo \"===\"; cat ~/.hermes/webui/.env 2>/dev/null; echo \"===\"; grep -r \"session_token\\|HERMES_WEBUI_PASSWORD\\|api_token\" ~/.hermes/config.yaml ~/.hermes/.env ~/.hermes/webui/ 2>/dev/null | head -20",
  "timeout": 10
}
```

### 🤖 Assistant — 2026-06-24T22:01:09Z

<details><summary>Reasoning</summary>

The user is asking about the "session token" for the gateway. They want to connect remotely from Windows. I need to understand what they mean — they're currently running the Hermes desktop GUI (which is the WebUI). They want to know how to connect to the gateway from another Windows machine.

Let me clarify what they need. There are a few possibilities:
1. They want the WebUI password/session to access the web interface from Windows
2. They want to connect the Hermes CLI on Windows to the gateway running on the Mac
3. They want an API token for the API server adapter

Looking at the memory, "WebUI is running on localhost:8787 (port 8787)" - so the WebUI is running.


I should check the gateway configuration to see what remote connection options are available and whether there's an API token or session token they need to use from the Windows machine.


</details>

**Tool call: terminal**

```json
{
  "command": "# Check WebUI config and the API server adapter / gateway settings\ncd ~/.hermes && grep -A10 \"web_server\\|api_server\\|webui\" config.yaml 2>/dev/null | grep -i \"port\\|host\\|token\\|password\\|bind\\|secret\\|auth\" | head -20\necho \"=== WebUI settings ===\"\ncat ~/.hermes/webui/api/settings.json 2>/dev/null | python3 -m json.tool 2>/dev/null | grep -i \"password\\|host\\|port\\|token\" | head -10\ne
