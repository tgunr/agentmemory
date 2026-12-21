---
type: Fact
title: # Update Hermes MCP config to target pve.local

source: hermes
session_id: local
description: # Update Hermes MCP config to target pve.local

source: hermes
session_id: local-318563119b6075a8d7350f8c559343b52daaee236c3463b0f9ac16dabaa5ca82
resource: hermes://session/local-318563119b6075a8d7350
resource: agentmemory://memory/mem_mxuafbie_1a5e4fe793d6
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_144508f3"]
timestamp: 2026-12-19T10:42:01.878Z
source: agentmemory
strength: 7
---
# Content

# Update Hermes MCP config to target pve.local

source: hermes
session_id: local-318563119b6075a8d7350f8c559343b52daaee236c3463b0f9ac16dabaa5ca82
resource: hermes://session/local-318563119b6075a8d7350f8c559343b52daaee236c3463b0f9ac16dabaa5ca82

# Conversation

- **Session ID:** `local-318563119b6075a8d7350f8c559343b52daaee236c3463b0f9ac16dabaa5ca82`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T21:03:08Z
- **Ended:** 2026-12-18T21:41:15Z
- **Messages:** 117
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_144508f3`
- **Tokens:** 115978 in / 110834 out

---

### 👤 User — 2026-12-18T21:03:49Z

# Kanban task t_144508f3: Update Hermes MCP config to target pve.local

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_144508f3

## Body
Goal: repoint the Hermes Agent configuration at the MCP servers now hosted on pve.local, leaving Mac-only servers untouched.

Approach:
1. Locate the active Hermes config (`hermes config path`, or ~/.hermes/config.yaml plus per-profile overrides). Make a timestamped backup before editing.
2. For each migrated server update its entry: for stdio servers set the command to `ssh pve.local '<start command>'`; for HTTP/SSE servers point the url at `http://pve.local:<port>/...`. Keep server names stable so existing tools do not break. Do not modify MAC_ONLY entries.
3. Validate the result: parse YAML/JSON (`python -c 'import yaml; yaml.safe_load(open(...))'` or `hermes config validate` if available), diff against the backup, and include the diff in the report.

Acceptance: every migrated entry addresses pve.local, Mac-only entries are identical to the backup, a timestamped backup and diff are attached, and the config parses cleanly.

## Recent work by @default
- t_3acafcc6 — Rsync portable MCP servers to pve.local and install dependencies (2026-12-18 15:02, just now): Migrated all 4 PORTABLE MCP servers from Mini.local to pve.local and made them runnable under systemd: agentmemory (:3111 MCP/REST, :3113 viewer, :49134 engine), docmost-mcp (:9701), mcp-ollama-router
- t_912d0aa4 — Prepare pve.local: target dirs, runtimes, and service supervision (2026-12-18 14:31, 32m ago): pve.local is ready to host the portable MCP servers. Created /opt/mcp/{agentmemory,docmost-mcp,mcp-ollama-router,zen-mcp-server,logs,shared} (davec:davec, setgid 2775) and verified all runtimes: node 
- t_dd4ebcfb — Inventory and classify MCP servers in mini:~/MCP_Local (2026-12-18 14:20, 42m ago): Inventoried all 7 top-level items under mini:~/MCP_Local (read-only) and classified 3 MAC_ONLY (turboquant-mlx, turboquant-mlx-work, hermes-webui-desktop-companion) vs 4 PORTABLE (agentmemory, docmost
- t_d289b758 — Fix CUA (2026-12-18 13:59, 1h ago): Fixed the real CUA defect: cua-spaces 0.4.0's CuaSpaceEnvironment._wrap_command() rejected the cwd_fallback kwarg Hermes v1.0.6 execute() passes, so every terminal-tool command failed with TypeError. 
- t_0d4483fe — Validate CUA install and smoke-test its runtime (2026-12-18 13:44, 1h ago): Lock, install and doctor are healthy: uv lock --check rc 0 (347 packages, md5 8f895cf886717fb96009337e1005dafd unchanged), hermes pm lock 'already current', pm install rc 0, pm doctor rc 0 with cua-dr


work kanban task t_144508f3

### 🤖 Assistant — 2026-12-18T21:04:03Z

**Tool call: kanban_show**

```json
{}
```

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.hermes/ 2>/dev/null | head -40; echo \"---CONFIG---\"; ls -la ~/.hermes/config.yaml 2>/dev/null; echo \"---PROFILES---\"; ls ~/.hermes/profiles/ 2>/dev/null"
}
```

### 🤖 Assistant — 2026-12-18T21:04:16Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && grep -n \"mcp_servers\" -A 200 config.yaml | head -150"
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-12-18T21:04:26Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_3acafcc6"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_dd4ebcfb"
}
```

### 🤖 Assistant — 2026-12-18T21:04:54Z

**Tool call: terminal**

```json
{
  "command": "hostname; whoami; echo \"--- IP ---\"; hostname -I 2>/dev/null; echo \"--- /opt/mcp ---\"; ls -la /opt/mcp/ 2>/dev/null; echo \"--- 
