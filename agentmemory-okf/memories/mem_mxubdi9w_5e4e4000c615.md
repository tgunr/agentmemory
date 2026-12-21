---
type: Fact
title: # Prepare pve.local: target dirs, runtimes, and service supervision

source: her
description: # Prepare pve.local: target dirs, runtimes, and service supervision

source: hermes
session_id: local-b13348210a95a9586040727d9155aaa82431e6db52ffacf844f6b0a40955c044
resource: hermes://session/local-
resource: agentmemory://memory/mem_mxubdi9w_5e4e4000c615
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_912d0aa4"]
timestamp: 2026-12-19T11:08:36.951Z
source: agentmemory
strength: 7
---
# Content

# Prepare pve.local: target dirs, runtimes, and service supervision

source: hermes
session_id: local-b13348210a95a9586040727d9155aaa82431e6db52ffacf844f6b0a40955c044
resource: hermes://session/local-b13348210a95a9586040727d9155aaa82431e6db52ffacf844f6b0a40955c044

# Conversation

- **Session ID:** `local-b13348210a95a9586040727d9155aaa82431e6db52ffacf844f6b0a40955c044`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T20:21:21Z
- **Ended:** 2026-12-18T20:36:31Z
- **Messages:** 69
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_912d0aa4`
- **Tokens:** 59238 in / 15034 out

---

### 👤 User — 2026-12-18T20:22:01Z

# Kanban task t_912d0aa4: Prepare pve.local: target dirs, runtimes, and service supervision

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_912d0aa4

## Body
Goal: make pve.local ready to host the portable MCP servers identified in the inventory (parent task on this board item).

Context: pve.local is the target Linux host (Debian/Proxmox family). The manifest lists runtimes, ports, and env requirements.

Approach:
1. SSH to pve.local; verify sudo access, disk space (df -h), architecture, and whether systemd system units (preferred) or user units plus linger are available.
2. Create the target tree /opt/mcp/<server> owned by the deploy user (or ~/MCP_Local if sudo is unavailable), plus a shared logs/ directory.
3. Install every runtime the manifest needs in one pass: node (record exact version via nvm or nodesource), python3 + venv + pip, uv if used, rsync, and any system libraries the servers require.
4. Confirm a systemd unit template is viable (system units preferred; user units with `loginctl enable-linger` otherwise).

Acceptance: each runtime version from the manifest is available on pve.local (`node -v`, `python3 -V`, `uv --version`), target directories exist with correct ownership, and a trivial smoke test (`node -e`, `python3 -c`) passes. Report exact versions and paths installed.

## Recent work by @default
- t_dd4ebcfb — Inventory and classify MCP servers in mini:~/MCP_Local (2026-12-18 14:20, just now): Inventoried all 7 top-level items under mini:~/MCP_Local (read-only) and classified 3 MAC_ONLY (turboquant-mlx, turboquant-mlx-work, hermes-webui-desktop-companion) vs 4 PORTABLE (agentmemory, docmost
- t_d289b758 — Fix CUA (2026-12-18 13:59, 22m ago): Fixed the real CUA defect: cua-spaces 0.4.0's CuaSpaceEnvironment._wrap_command() rejected the cwd_fallback kwarg Hermes v1.0.6 execute() passes, so every terminal-tool command failed with TypeError. 
- t_0d4483fe — Validate CUA install and smoke-test its runtime (2026-12-18 13:44, 37m ago): Lock, install and doctor are healthy: uv lock --check rc 0 (347 packages, md5 8f895cf886717fb96009337e1005dafd unchanged), hermes pm lock 'already current', pm install rc 0, pm doctor rc 0 with cua-dr
- t_0c4ea34f — New Phone number for https://carltoncrafted.com (2026-12-16 16:26, 1d ago): New Carlton Crafted number 936-504-3330 is live: voip.ms DID routed through the FreePBX trunk into its own time condition (Mon-Fri 09:00-18:00, identical to the parent's) with Carlton Crafted IVR/anno
- t_8a444d78 — Apply announcement and business hours, then verify end-to-end (2026-12-16 16:15, 1d ago): Applied Carlton Crafted business-hours parity and announcements: new voip.ms DID 936-504-3330 now routes to the FreePBX trunk (account:581289_fpbx) into new time condition 2 (identical 09:00-18:00 mon


work kanban task t_912d0aa4

### 🤖 Assistant — 2026-12-18T20:22:09Z

**Tool call: kanban_show**

```json
{}
```

**Tool call: skill_view**

```json
{
  "name": "kanban-worker"
}
```

### 🤖 Assistant — 2026-12-18T20:22:16Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_dd4ebcfb"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_095f8e94"
}
```

### 🤖 Assistant — 2026-12-18T20:22:27Z

**Tool call: read_file**

```json
{
  "path": "/home/davec/.hermes/kanban/attachments/t_dd4ebcfb/mcp_manifest.md"
}
```

### 🤖 Assistant — 2026-12-18T20:23:08Z

**Tool call: terminal**

```json
{
  "command": "hostname; uname -a; whoami; id; sudo -n true && echo SUDO_OK || echo SUDO_NO; df -h / /opt 2>/dev/null; echo ---; systemctl --version | head -2; echo --
