---
type: Fact
title: # Update phone number to 9365043330 on carltoncrafted.com

source: hermes
sessio
description: # Update phone number to 9365043330 on carltoncrafted.com

source: hermes
session_id: local-3ac6f494be552d0e14dbdffabf861dc8dcbf3ab60c91c1680d15394024927640
resource: hermes://session/local-3ac6f494be
resource: agentmemory://memory/mem_mxuahvlw_0ab4b41b1867
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_9a871617"]
timestamp: 2026-12-19T10:44:00.647Z
source: agentmemory
strength: 7
---
# Content

# Update phone number to 9365043330 on carltoncrafted.com

source: hermes
session_id: local-3ac6f494be552d0e14dbdffabf861dc8dcbf3ab60c91c1680d15394024927640
resource: hermes://session/local-3ac6f494be552d0e14dbdffabf861dc8dcbf3ab60c91c1680d15394024927640

# Conversation

- **Session ID:** `local-3ac6f494be552d0e14dbdffabf861dc8dcbf3ab60c91c1680d15394024927640`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T21:49:24Z
- **Ended:** 2026-12-18T22:30:58Z
- **Messages:** 155
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_9a871617`
- **Tokens:** 90833 in / 84852 out

---

### 👤 User — 2026-12-18T21:49:55Z

# Kanban task t_9a871617: Update phone number to 9365043330 on carltoncrafted.com

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_9a871617

## Body
Goal: Every phone number displayed or dialed on https://carltoncrafted.com reads 9365043330 (render as 936-504-3330 or (936) 504-3330 to match existing style).

Approach:
1. Crawl the live site (home, contact, about, footer, header, product/service pages, policy pages) and note every place a phone number appears, including tel: href links and structured data (schema.org LocalBusiness telephone), email signatures embedded in page text, and any Google/Meta business listing widgets the site pulls in.
2. Find the source of truth: CMS/admin panel, site template/footer include, theme settings, or repository. Change it there rather than editing rendered HTML.
3. Replace all instances, including tel:+1... link targets, so no old number remains anywhere in the markup.

Acceptance criteria:
- A full-site search finds zero occurrences of the old number.
- tel: links dial 9365043330.
- Changes are visible on the live site and cached/regenerated pages are purged.
Report exactly which pages/files were changed and list any number you could not reach.

## Recent work by @default
- t_7af13b2d — Verify migrated MCP servers and Hermes connectivity end to end (2026-12-18 15:42, 6m ago): Verified all 4 migrated MCP servers run on pve and answer real MCP handshakes, and that Hermes can use 3 of the 4 end to end. agentmemory (54 tools, memory_profile PASS, livez ok), docmost-mcp (11 too
- t_144508f3 — Update Hermes MCP config to target pve.local (2026-12-18 15:36, 13m ago): Repointed the 4 migrated MCP servers (agentmemory, docmost, zen, ollama-router) at pve's /opt/mcp installs in all 5 Hermes configs (root + default/ctc/free/systems), keeping server names stable; every
- t_3acafcc6 — Rsync portable MCP servers to pve.local and install dependencies (2026-12-18 15:02, 47m ago): Migrated all 4 PORTABLE MCP servers from Mini.local to pve.local and made them runnable under systemd: agentmemory (:3111 MCP/REST, :3113 viewer, :49134 engine), docmost-mcp (:9701), mcp-ollama-router
- t_912d0aa4 — Prepare pve.local: target dirs, runtimes, and service supervision (2026-12-18 14:31, 1h ago): pve.local is ready to host the portable MCP servers. Created /opt/mcp/{agentmemory,docmost-mcp,mcp-ollama-router,zen-mcp-server,logs,shared} (davec:davec, setgid 2775) and verified all runtimes: node 
- t_dd4ebcfb — Inventory and classify MCP servers in mini:~/MCP_Local (2026-12-18 14:20, 1h ago): Inventoried all 7 top-level items under mini:~/MCP_Local (read-only) and classified 3 MAC_ONLY (turboquant-mlx, turboquant-mlx-work, hermes-webui-desktop-companion) vs 4 PORTABLE (agentmemory, docmost


work kanban task t_9a871617

### 🤖 Assistant — 2026-12-18T21:50:03Z

**Tool call: kanban_show**

```json
{}
```

**Tool call: skill_view**

```json
{
  "name": "carltoncrafted-website"
}
```

### 🤖 Assistant — 2026-12-18T21:50:33Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_32793af7"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /alpha/sites/cc | head -40; echo ---; grep -rInE '726[^0-9]{0,3}999[^0-9]{0,3}1835|999[^0-9]{0,3}1835|\\+?1?7269991835' /alpha/sites/cc --include='*.php' --include='*.html' --include='*.js' --include='*.json' --include='*.css' --include='*.xml' --include='*.txt' --include='*.md' 2>/dev/null | head -80",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-18T21:50:43Z

**Tool call: terminal**

```json
{
  "command": "cd /alpha/sites/cc && grep -r
