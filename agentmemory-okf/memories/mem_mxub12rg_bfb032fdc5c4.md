---
type: Fact
title: # Rsync portable MCP servers to pve.local and install dependencies

source: herm
description: # Rsync portable MCP servers to pve.local and install dependencies

source: hermes
session_id: local-83702b7c13f0497901d5cd0747cb1bae4e627a13bb180515845ad30299d70a20
resource: hermes://session/local-8
resource: agentmemory://memory/mem_mxub12rg_bfb032fdc5c4
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_3acafcc6"]
timestamp: 2026-12-19T10:58:56.645Z
source: agentmemory
strength: 7
---
# Content

# Rsync portable MCP servers to pve.local and install dependencies

source: hermes
session_id: local-83702b7c13f0497901d5cd0747cb1bae4e627a13bb180515845ad30299d70a20
resource: hermes://session/local-83702b7c13f0497901d5cd0747cb1bae4e627a13bb180515845ad30299d70a20

# Conversation

- **Session ID:** `local-83702b7c13f0497901d5cd0747cb1bae4e627a13bb180515845ad30299d70a20`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T20:31:32Z
- **Ended:** 2026-12-18T21:07:28Z
- **Messages:** 133
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_3acafcc6`
- **Tokens:** 84551 in / 44391 out

---

### 👤 User — 2026-12-18T20:32:05Z

# Kanban task t_3acafcc6: Rsync portable MCP servers to pve.local and install dependencies

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_3acafcc6

## Body
Goal: copy every PORTABLE MCP server from the Mac mini to pve.local and make it runnable under systemd.

Approach:
1. From the manifest, skip MAC_ONLY entries. For each portable server run `rsync -av --exclude node_modules --exclude .venv --exclude __pycache__ mini:~/MCP_Local/<name>/ pve:/opt/mcp/<name>/` (adjust user and paths).
2. Copy .env/secret files separately, chmod 600 them, and never print secret values in logs or reports.
3. On pve.local reinstall dependencies per server: `npm ci`, `pip install -r requirements.txt` inside a venv, or `uv sync`.
4. Create one systemd unit per server (mcp-<name>.service) with WorkingDirectory, ExecStart from the manifest, EnvironmentFile, Restart=on-failure, and a unique port; run `systemctl daemon-reload`.

Acceptance: file checksums match the source for tracked files, dependency installs finish without errors, one verified unit exists per portable server (`systemd-analyze verify`), and the report lists migrated vs skipped servers with reasons.

## Recent work by @default
- t_912d0aa4 — Prepare pve.local: target dirs, runtimes, and service supervision (2026-12-18 14:31, just now): pve.local is ready to host the portable MCP servers. Created /opt/mcp/{agentmemory,docmost-mcp,mcp-ollama-router,zen-mcp-server,logs,shared} (davec:davec, setgid 2775) and verified all runtimes: node 
- t_dd4ebcfb — Inventory and classify MCP servers in mini:~/MCP_Local (2026-12-18 14:20, 10m ago): Inventoried all 7 top-level items under mini:~/MCP_Local (read-only) and classified 3 MAC_ONLY (turboquant-mlx, turboquant-mlx-work, hermes-webui-desktop-companion) vs 4 PORTABLE (agentmemory, docmost
- t_d289b758 — Fix CUA (2026-12-18 13:59, 32m ago): Fixed the real CUA defect: cua-spaces 0.4.0's CuaSpaceEnvironment._wrap_command() rejected the cwd_fallback kwarg Hermes v1.0.6 execute() passes, so every terminal-tool command failed with TypeError. 
- t_0d4483fe — Validate CUA install and smoke-test its runtime (2026-12-18 13:44, 47m ago): Lock, install and doctor are healthy: uv lock --check rc 0 (347 packages, md5 8f895cf886717fb96009337e1005dafd unchanged), hermes pm lock 'already current', pm install rc 0, pm doctor rc 0 with cua-dr
- t_0c4ea34f — New Phone number for https://carltoncrafted.com (2026-12-16 16:26, 1d ago): New Carlton Crafted number 936-504-3330 is live: voip.ms DID routed through the FreePBX trunk into its own time condition (Mon-Fri 09:00-18:00, identical to the parent's) with Carlton Crafted IVR/anno


work kanban task t_3acafcc6

### 🤖 Assistant — 2026-12-18T20:32:41Z

Your request was not processed. Send it again if you still want me to carry it out.

### 👤 User — 2026-12-18T20:33:01Z

[System: the previous turn ended UNFINISHED — the API call failed after all retries and the turn was interrupted (recovery attempt 1/3). Error: HTTP 503: Service temporarily unavailable. Retry after 5s..

Task `t_3acafcc6` is still `running`. This is the SAME session, with your full context — nothing you already read, wrote, or computed is lost. Do NOT start over.

Do this immediately:
1. If the interrupted turn was mid tool-call, re-check the on-disk state of whatever it was writing before continuing (the action may not have executed).
2. Continue the task from where it stopped and finish any remaining deliverable.
3. End with a terminal `kanban_complete(summary=..., artifacts=[...])` if the work is done, or `kanb
