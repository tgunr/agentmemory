---
type: Fact
title: # Define PopClip-to-Hermes integration contract

source: hermes
session_id: loca
description: # Define PopClip-to-Hermes integration contract

source: hermes
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
resource: hermes://session/local-28c6b1b8986589d37fe7
resource: agentmemory://memory/mem_mxvmw7fl_67144804f9e5
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_1d79f8ff"]
timestamp: 2026-12-20T09:18:50.427Z
source: agentmemory
strength: 7
---
# Content

# Define PopClip-to-Hermes integration contract

source: hermes
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
resource: hermes://session/local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d

# Conversation

- **Session ID:** `local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T10:40:55Z
- **Ended:** 2026-12-19T11:23:21Z
- **Messages:** 163
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_1d79f8ff`
- **Tokens:** 248757 in / 62939 out

---

### 👤 User — 2026-12-19T10:41:43Z

# Kanban task t_1d79f8ff: Define PopClip-to-Hermes integration contract

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_1d79f8ff

## Body
You are defining the contract for a PopClip extension that sends selected text or clipboard text into Hermes as chat content. Inspect the local Hermes API/docs or configuration available in the workspace to identify the chat-ingest endpoint, required auth, request shape, response/error behavior, and whether a local URL or deep link is preferred. If no API exists, specify a small HTTP adapter contract (POST JSON with text, source, timestamp, optional conversation id, bearer token) and document assumptions. Write `popclip-hermes/INTEGRATION.md` containing the endpoint URL template, auth header/config keys, payload example, success/error handling, clipboard fallback semantics, and security notes. Acceptance: a developer can implement the extension without guessing; all unknowns are marked as configurable. Do not build the extension yet.

## Recent work by @default
- t_f621ea90 — Outbound caller ID still 7269991835 on voipms trunk/route (and leftover CARLTON TC test context) (2026-12-18 19:14, 9h ago): Outbound caller ID now presents 9365043330 end to end. On the FreePBX VM: voipms trunk outcid, voipms-out route outcid and extensions 100/101 outbound CID all set to 9365043330 (plus the live astDB AM
- t_c0664614 — Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context) (2026-12-18 18:51, 9h ago): Fixed the dead 7269991835 inbound route: time condition 1's true destination was the legacy 'ivr,1,1' (no such context) and now points at IVR 1 ('ivr-1,s,1') like TC2 does for ivr-2; reloaded FreePBX.
- t_4a108917 — Enable ollama-router in Hermes once Ollama runs on pve (2026-12-18 18:40, 10h ago): Enabled ollama-router end to end on pve: added a user-level ollama.service (Ollama 0.9.6 on 127.0.0.1:11434, enabled + lingering, system unit stays masked), set HF_HUB_OFFLINE=1/OLLAMA_HOST/PYTHONPATH
- t_8bf46ced — Deploy Docmost app on pve (:4000) so docmost-mcp tools work (2026-12-18 18:14, 10h ago): Deployed Docmost on pve with rootful Podman (docmost + postgres:18 + redis:8 on a dedicated network, :4000 published) and created the first workspace/owner account. Fixed the real MCP bug too: DOCMOST
- t_32793af7 — Chage phone number (2026-12-18 17:38, 11h ago): Root ask is done and verified: carltoncrafted.com shows only 936-504-3330 (tel:9365043330 on contact.php, zero occurrences of the old numbers across 120 crawled URLs, desktop DOM and 390px mobile view


work kanban task t_1d79f8ff

### 🤖 Assistant — 2026-12-19T10:41:51Z

**Tool call: kanban_show**

```json
{}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

**Tool call: terminal**

```json
{
  "command": "pwd; ls -la; echo ---; ls ~/.hermes | head -50; echo ---; ls ~/.hermes/hermes-agent 2>/dev/null | head -50"
}
```

### 🤖 Assistant — 2026-12-19T10:42:49Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && ls gateway/platforms | head -40; echo ---; ls tui_gateway 2>/dev/null; echo ---; ls hermes_cli | head; echo ---; ls website/docs 2>/dev/null; echo ---; grep -rl \"api_server\\|API Server\" --include=*.py gateway hermes_cli | head -20"
}
```

**Tool call: search_files**

```json
{
  "pattern": "hermes://|deep link|deeplink|url scheme",
  "path": "/home/davec/.hermes/hermes-agent",
  "file_glob": "*.{py,md,ts,tsx,js}",
  "limit": 40,
  "output_mode": "files_only"
}
```

### 🤖 Assistant — 2026-12-19T10:43:06Z

**Tool call: terminal**

`
