---
type: Fact
title: # Deploy Docmost app on pve (:4000) so docmost-mcp tools work

source: hermes
se
description: # Deploy Docmost app on pve (:4000) so docmost-mcp tools work

source: hermes
session_id: local-f9b4b494b4533f34f34baf4fb72e2f70cb441083ca2cd61bfb3558a64e3aa1e1
resource: hermes://session/local-f9b4b4
resource: agentmemory://memory/mem_mxubyhmc_49dbe7013e99
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_8bf46ced"]
timestamp: 2026-12-19T11:24:55.515Z
source: agentmemory
strength: 7
---
# Content

# Deploy Docmost app on pve (:4000) so docmost-mcp tools work

source: hermes
session_id: local-f9b4b494b4533f34f34baf4fb72e2f70cb441083ca2cd61bfb3558a64e3aa1e1
resource: hermes://session/local-f9b4b494b4533f34f34baf4fb72e2f70cb441083ca2cd61bfb3558a64e3aa1e1

# Conversation

- **Session ID:** `local-f9b4b494b4533f34f34baf4fb72e2f70cb441083ca2cd61bfb3558a64e3aa1e1`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T23:39:37Z
- **Ended:** 2026-12-19T00:19:19Z
- **Messages:** 195
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_8bf46ced`
- **Tokens:** 248703 in / 56682 out

---

### 👤 User — 2026-12-18T23:40:07Z

# Kanban task t_8bf46ced: Deploy Docmost app on pve (:4000) so docmost-mcp tools work

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_8bf46ced

## Body
Follow-up from t_7af13b2d (MCP verification). docmost-mcp itself is healthy on pve: systemd user unit mcp-docmost-mcp.service is running (socat on 127.0.0.1:9701) and an MCP initialize + tools/list handshake returns 11 tools (docmost-mcp 1.0.0). But every tool call fails: mcp__docmost__get_workspace -> "connect ECONNREFUSED 10.1.2.1:4000" because the Docmost web app is not running on pve.

Evidence gathered:
- Nothing listens on :4000 (`ss -ltn`).
- /opt/docmost/docker-compose.yml exists (docmost/docmost:latest, ports 4000:3000, APP_URL http://docmost.polymicro.net) but the docker engine is NOT installed on pve (`docker: command not found`); podman is present with no containers.
- Postgres :5432 and redis :6379 already listen on the host, so the compose file's bundled db/redis may conflict or be redundant.
- sudo is blocked in headless kanban runs (approvals.single_query_mode), so any root steps must be prepared as commands for the user to run.

Acceptance: :4000 answers (HTTP 200/redirect), and mcp__docmost__get_workspace returns a workspace from a Hermes session. Report what was installed/started and how it is supervised.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_7af13b2d (completed 1h ago)
Verified all 4 migrated MCP servers run on pve and answer real MCP handshakes, and that Hermes can use 3 of the 4 end to end. agentmemory (54 tools, memory_profile PASS, livez ok), docmost-mcp (11 tools) and zen-mcp-server (18 tools; version tool PASS) are healthy; docmost tool calls fail only because the Docmost app on :4000 is not deployed, and ollama-router (2 tools, handshake PASS) is deliberately disabled in every Hermes config with no Ollama backend on pve. Filed follow-ups t_8bf46ced (Docmost on :4000) and t_4a108917 (wire ollama-router after Ollama). The mini originals were not touched and can be decommissioned after sign-off.
_metadata_: `{"acceptance_table": {"agentmemory": {"hermes_sees_tools": "yes (54)", "running": "yes (:3111/:3113/:49134)", "smoke": "PASS - memory_profile returned; /agentmemory/livez ok, /agentmemory/health 401 secret-protected"}, "docmost-mcp": {"hermes_sees_tools": "yes (11)", "running": "yes (:9701, handshake 11 tools)", "smoke": "PARTIAL - get_workspace -> ECONNREFUSED 10.1.2.1:4000 (Docmost app not deployed)"}, "mcp-ollama-router": {"hermes_sees_tools": "no (enabled:false everywhere, absent from root config)", "running": "yes (:9702, handshake 2 tools)", "smoke": "MCP handshake PASS; not invocable from Hermes - needs Ollama :11434 + HF_HUB_OFFLINE=1"}, "zen-mcp-server": {"hermes_sees_tools": "yes (20 in session)", "running": "yes (:9703, handshake 18 tools)", "smoke": "PASS - version 9.4.1, 91 models, providers configured"}}, "artifacts": ["/home/davec/.hermes/kanban/attachments/t_7af13b2d/VERIFY-MCP-REPORT.md"], "follow_ups": {"t_4a108917": "Enable ollama-router in Hermes once Ollama runs on pve", "t_8bf46ced": "Deploy Docmost app on pve (:4000) so docmost-mcp tools work"}, "hermes_restart": "not performed - worker runs under the pve gateway; running gateway already spawns /opt/mcp servers (ps evidence) and tools answered live", "originals_on_mini": "untouched; can be deco
