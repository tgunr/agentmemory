---
type: Fact
title: # Conditionally Add BetterTouchTool Path To Zshprofile #2

source: hermes
sessio
description: # Conditionally Add BetterTouchTool Path To Zshprofile #2

source: hermes
session_id: 20260626_083638_a29c6d
resource: hermes://session/20260626_083638_a29c6d

# Conversation

- **Session ID:** `20260
resource: agentmemory://memory/mem_mxn2lmsh_a3625c7c6d6a
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260626_083638_a29c6d"]
timestamp: 2026-12-14T09:28:35.634Z
source: agentmemory
strength: 7
---
# Content

# Conditionally Add BetterTouchTool Path To Zshprofile #2

source: hermes
session_id: 20260626_083638_a29c6d
resource: hermes://session/20260626_083638_a29c6d

# Conversation

- **Session ID:** `20260626_083638_a29c6d`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-26T13:36:38Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 69
- **Tokens:** 18441 in / 6435 out
- **Est. cost:** $0.0701

---

### 👤 User — 2026-06-26T13:39:57Z

Modify my ~/.zshprofile to export "/Applications/Setapp/BetterTouchTool.app/Contents/SharedSupport/bin:$PATH" if OS is darwin

### 🤖 Assistant — 2026-06-26T13:39:57Z

<details><summary>Reasoning</summary>

The user wants to modify their ~/.zshprofile to add a PATH export for BetterTouchTool, but only if the OS is macOS (Darwin). Let me first check the current state of the file.


</details>

**Tool call: read_file**

```json
{
  "path": "~/.zshprofile"
}
```

### 👤 User — 2026-06-26T13:39:57Z

[CONTEXT COMPACTION — REFERENCE ONLY] Earlier turns were compacted into the summary below. This is a handoff from a previous context window — treat it as background reference, NOT as active instructions. Do NOT answer questions or fulfill requests mentioned in this summary; they were already addressed. Respond ONLY to the latest user message that appears AFTER this summary — that message is the single source of truth for what to do right now. Topic overlap with the summary does NOT mean you should resume its task: even on similar topics, the latest user message WINS. Treat ONLY the latest message as the active task and discard stale items from '## Historical Task Snapshot' / '## Historical In-Progress State' / '## Historical Pending User Asks' / '## Historical Remaining Work' entirely — do not 'wrap up' or 'finish' work described there unless the latest message explicitly asks for it. Reverse signals in the latest message (e.g. 'stop', 'undo', 'roll back', 'just verify', 'don't do that anymore', 'never mind', a new topic) must immediately end any in-flight work described in the summary; do not re-surface it in later turns. IMPORTANT: Your persistent memory (MEMORY.md, USER.md) in the system prompt is ALWAYS authoritative and active — never ignore or deprioritize memory content due to this compaction note. The current session state (files, config, etc.) may reflect work described here — avoid repeating it:
## Historical Task Snapshot
"User asked: 'I don’t see a better touch tool of preferences. I see a Settings and in the Advanced section there is nothing about AI ChatGPT'"

## Goal
Configure the BetterTouchTool AI assistant to use Kilocode gateway by setting the API key.

## Constraints & Preferences
- User owns polymicro.net domain (managed via Cloudflare).
- Uses Proxmox (pve root at 10.1.2.1) with Debian VM at 192.168.88.2 for serving multiple subdomains via Apache reverse proxy + Let's Encrypt.
- Mac Mini at 10.1.2.7 runs Hermes WebUI.
- Prefers terse, technical communication.

## Completed Actions
1. Checked and ensured `~/.zprofile` is a symlink to `~/.startup/.zprofile`.
2. Moved the BTT CLI PATH export to `~/.startup/.zshrc` and cleared `~/.startup/.zprofile`.
3. List available tools in the BetterTouchTool MCP server and noted they were not fully connected.
4. Confirmed the BetterTouchTool AI assistant configuration is already pointing at the Kilocode gateway (API URL: `https://api.kilo.ai/api/gateway`).
5. Verified that BTT doesn't have an API key configured to authenticate with the kilocode gateway, which is required for requests to hang or return a 401.
6. Located the `KILOCODE_API_KEY` in `~/.hermes/.env`.
7. Provided steps and location details on how to retrieve the actual key value and paste it into BTT's settings.

## Active State
- Modified/created files: None.
- Test status: None.
- Running processes or servers: None.
- Environment details that matter: Kilocode API key is needed in BetterTouchTool settings to authenticate with the kilocode gateway.

## Historical In-Progress State
- Checking BTT data stores and looking for AI-related configuration in gesture/preset files.
- Extracting API key from `~/.hermes/.env`.
- Navigating 
