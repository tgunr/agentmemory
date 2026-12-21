---
type: Fact
title: # Set VoIP/MS voice menus to announce "Carlton Crafted

source: hermes
session_i
description: # Set VoIP/MS voice menus to announce "Carlton Crafted

source: hermes
session_id: local-c45881550b2d8b0adee4194807c633bfb2ce841f1b5e645eb7f274b55e5bb443
resource: hermes://session/local-c45881550b2d8
resource: agentmemory://memory/mem_mxubinhy_bdcdebe94c54
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_ffa2872e"]
timestamp: 2026-12-19T11:12:36.820Z
source: agentmemory
strength: 7
---
# Content

# Set VoIP/MS voice menus to announce "Carlton Crafted

source: hermes
session_id: local-c45881550b2d8b0adee4194807c633bfb2ce841f1b5e645eb7f274b55e5bb443
resource: hermes://session/local-c45881550b2d8b0adee4194807c633bfb2ce841f1b5e645eb7f274b55e5bb443

# Conversation

- **Session ID:** `local-c45881550b2d8b0adee4194807c633bfb2ce841f1b5e645eb7f274b55e5bb443`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T22:26:17Z
- **Ended:** 2026-12-18T23:07:37Z
- **Messages:** 174
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_ffa2872e`
- **Tokens:** 189923 in / 52616 out

---

### 👤 User — 2026-12-18T22:26:50Z

# Kanban task t_ffa2872e: Set VoIP/MS voice menus to announce "Carlton Crafted"

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_ffa2872e

## Body
Goal: On the VoIP / Microsoft (Teams Phone) account for Carlton Crafted, every voice menu, auto attendant, and greeting says "Carlton Crafted" (and the main line is 9365043330 where applicable).

Approach:
1. Log into the admin console (Microsoft Teams admin center / phone system admin, plus the VoIP provider portal) and inventory all auto attendants, call queues, IVR menus, holiday/time-of-day greetings, and voicemail greetings.
2. Update the text-to-speech text or re-record each prompt so the company name is spoken as "Carlton Crafted" clearly and consistently; keep any existing menu options and key mappings intact.
3. Confirm the main number published on the website matches the account's primary number, and check transcription/pronunciation so the name is not garbled.

Acceptance criteria:
- Every menu/greeting in the account says "Carlton Crafted" (list each one updated).
- Call-flow options still work (test by dialing through each menu path).
- No prompt references a different company name or old number.
Report the list of prompts changed, before/after text, and test-call results.

## Recent work by @default
- t_9a871617 — Update phone number to 9365043330 on carltoncrafted.com (2026-12-18 16:25, just now): Crawled the whole site (home, contact, about, coming-soon, designs, signs, wall, sitemap, admin login) plus the two Apache trees behind it and found every phone number: the live site already shows 936
- t_7af13b2d — Verify migrated MCP servers and Hermes connectivity end to end (2026-12-18 15:42, 43m ago): Verified all 4 migrated MCP servers run on pve and answer real MCP handshakes, and that Hermes can use 3 of the 4 end to end. agentmemory (54 tools, memory_profile PASS, livez ok), docmost-mcp (11 too
- t_144508f3 — Update Hermes MCP config to target pve.local (2026-12-18 15:36, 50m ago): Repointed the 4 migrated MCP servers (agentmemory, docmost, zen, ollama-router) at pve's /opt/mcp installs in all 5 Hermes configs (root + default/ctc/free/systems), keeping server names stable; every
- t_3acafcc6 — Rsync portable MCP servers to pve.local and install dependencies (2026-12-18 15:02, 1h ago): Migrated all 4 PORTABLE MCP servers from Mini.local to pve.local and made them runnable under systemd: agentmemory (:3111 MCP/REST, :3113 viewer, :49134 engine), docmost-mcp (:9701), mcp-ollama-router
- t_912d0aa4 — Prepare pve.local: target dirs, runtimes, and service supervision (2026-12-18 14:31, 1h ago): pve.local is ready to host the portable MCP servers. Created /opt/mcp/{agentmemory,docmost-mcp,mcp-ollama-router,zen-mcp-server,logs,shared} (davec:davec, setgid 2775) and verified all runtimes: node


work kanban task t_ffa2872e

### 🤖 Assistant — 2026-12-18T22:26:56Z

<details><summary>Reasoning</summary>

rt1.prd1.8Gm61aYcb7E1fNObpHQkimEB0DKvE/L4ElwPnJ7hweQWICXWg+XWMpBPjOExhALSV5z2f2p5aL3cuTqYyGz/KMKgxMw9GG000MA8Ip41KK3Wl3enoS1X+6PaI7qpXnF4SV+1bZwZfMOEgiSxlgAtu+OxxcaLCmd5tLWgRGQMTelP8u3xH4sERWEvC2YCl/bf5DNi7ayP00NokGElDSdxdrHpZ2QvW4MfhmtiunfVVoLEnyqWXS4AEUrygEjLal7BL6I07zNPUl/QmZCdaZ3WWFkTWyXR/T/tSmS4FRjDE309yJZstKbAyUblDrtzUwZzpIAV6vAgl2bTfRgc3HhOv1dEOHFsd5utO9uxp6t1JYZkxQpJ9XzcYoqXI8OkBm6gwS9v855lIb/heEwkB0KXi8yTWLqCKtnQU56Dj0St3Tt6XWCa57dGBeBttRxv5b9QwRgi86WQwO/Pbn3KkRlwtAs1T7voBIOJwhwHznsm514TIQ==

</details>

**Tool call: kanban_show**

```json
{
  "task_id": "t_ffa2872e"
}
```

### 🤖 Assistant — 2026-12-18T22:27:02Z

<details><summar
