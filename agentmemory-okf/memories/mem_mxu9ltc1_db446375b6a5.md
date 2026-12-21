---
type: Fact
title: # Relocate MCP

source: hermes
session_id: local-056e4037f963d21bd28675c797bb942
description: # Relocate MCP

source: hermes
session_id: local-056e4037f963d21bd28675c797bb942addad661dcfbd80494a4c8c2d99c07618
resource: hermes://session/local-056e4037f963d21bd28675c797bb942addad661dcfbd80494a4c8
resource: agentmemory://memory/mem_mxu9ltc1_db446375b6a5
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_095f8e94"]
timestamp: 2026-12-19T10:19:04.666Z
source: agentmemory
strength: 7
---
# Content

# Relocate MCP

source: hermes
session_id: local-056e4037f963d21bd28675c797bb942addad661dcfbd80494a4c8c2d99c07618
resource: hermes://session/local-056e4037f963d21bd28675c797bb942addad661dcfbd80494a4c8c2d99c07618

# Conversation

- **Session ID:** `local-056e4037f963d21bd28675c797bb942addad661dcfbd80494a4c8c2d99c07618`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T21:43:02Z
- **Ended:** 2026-12-18T21:50:55Z
- **Messages:** 11
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_095f8e94`
- **Tokens:** 35529 in / 5035 out

---

### 👤 User — 2026-12-18T21:43:42Z

# Kanban task t_095f8e94: Relocate MCP

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_095f8e94

## Body
Move non mac mcp servers from mini ~/MCP_Local to pve.local and adjust hermes config accordingly

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_144508f3 (completed 7m ago)
Repointed the 4 migrated MCP servers (agentmemory, docmost, zen, ollama-router) at pve's /opt/mcp installs in all 5 Hermes configs (root + default/ctc/free/systems), keeping server names stable; every other entry is byte-identical to the timestamped backup and all 5 files parse cleanly. Live MCP handshakes with the new commands: agentmemory 54 tools, docmost 11, zen 18, ollama-router 2. pve-bound listeners are 127.0.0.1-only, so a pve.local URL would be unreachable from the Macs; the local /opt/mcp paths are the verified equivalent for this host. ollama-router still needs HF_HUB_OFFLINE=1 to start (expired HF token, model cached) and agentmemory on pve is a fresh instance, not the mini's memory data.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_144508f3/MCP-REPOINT-REPORT.md", "/home/davec/.hermes/kanban/attachments/t_144508f3/mcp-repoint-20261218-152920.diff", "/home/davec/.hermes/kanban/attachments/t_144508f3/mcp-config-backup-20261218-152920.tar.gz"], "backup": "~/.hermes/backups/mcp-repoint-20261218-152920/ (also mcp-config-backup-20261218-152920.tar.gz)", "changed_files": ["~/.hermes/config.yaml", "~/.hermes/profiles/default/config.yaml", "~/.hermes/profiles/ctc/config.yaml", "~/.hermes/profiles/free/config.yaml", "~/.hermes/profiles/systems/config.yaml"], "design_note": "pve listeners bind 127.0.0.1 only (from mini all ports CLOSED; http://pve.local:3111 from pve -> 000, 127.0.0.1 -> 200), so http://pve.local:<port> URLs were not used; ssh pve.local stdio form was tested and handshakes but is unnecessary on the host itself and loses the systemd env files", "diff": "mcp-repoint-20261218-152920.diff (228 lines, 5 files)", "entries_repointed": {"agentmemory": {"command": "/opt/mcp/agentmemory/dist/standalone.mjs"}, "docmost": {"args": ["/opt/mcp/docmost-mcp/build/index.js"], "command": "/usr/bin/node"}, "ollama-router": {"command": "/opt/mcp/mcp-ollama-router/.venv/bin/python", "env.PYTHONPATH": "/opt/mcp/mcp-ollama-router/src"}, "zen": {"args": ["/opt/mcp/zen-mcp-server/server.py"], "command": "/opt/mcp/zen-mcp-server/.venv/bin/python"}}, "known_limits": ["ollama-router needs HF_HUB_OFFLINE=1 on pve (expired HF token 'Mistral'; bge-small cached) - not added, out of scope", "docmost-mcp tools need Docmost API :4000 which is not listening", "ollama-router cannot answer until Ollama runs on pve (masked)", "pve agentmemory is a fresh instance; mini still holds the real 683MB memory data on :3111"], "read_only_elsewhere": ["mini.local configs (via SSH, only for read-only comparison)", "pro.local (read-only check: no mcp_servers block)", "server code under /opt/mcp (no changes)"], "untouched": ["turboquant-mlx", "turboquant-mlx-work", "hermes-webui-desktop-companion"], "validation": {"hermes_mcp_list": "agentmemory/docmost/zen resolve to /opt/mcp paths", "mcp_handshakes": {"agentmemory": 54, "docmost": 11, "ollama-router": 2, "zen": 18}, "non_target_entries_identical": "PASS (check_untouched.py, all 5 files)", "yaml_parse": "all 5 OK, entry counts unchanged: ro
