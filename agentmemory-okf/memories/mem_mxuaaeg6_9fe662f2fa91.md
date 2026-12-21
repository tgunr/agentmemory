---
type: Fact
title: # Verify migrated MCP servers and Hermes connectivity end to end

source: hermes
description: # Verify migrated MCP servers and Hermes connectivity end to end

source: hermes
session_id: local-1ba03b9188afce3989a65d296183919f502ea5308e97445deee656c5e3c69be0
resource: hermes://session/local-1ba
resource: agentmemory://memory/mem_mxuaaeg6_9fe662f2fa91
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_7af13b2d"]
timestamp: 2026-12-19T10:38:11.407Z
source: agentmemory
strength: 7
---
# Content

# Verify migrated MCP servers and Hermes connectivity end to end

source: hermes
session_id: local-1ba03b9188afce3989a65d296183919f502ea5308e97445deee656c5e3c69be0
resource: hermes://session/local-1ba03b9188afce3989a65d296183919f502ea5308e97445deee656c5e3c69be0

# Conversation

- **Session ID:** `local-1ba03b9188afce3989a65d296183919f502ea5308e97445deee656c5e3c69be0`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T21:36:57Z
- **Ended:** 2026-12-18T21:48:01Z
- **Messages:** 47
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_7af13b2d`
- **Tokens:** 78686 in / 12874 out

---

### 👤 User — 2026-12-18T21:37:30Z

# Kanban task t_7af13b2d: Verify migrated MCP servers and Hermes connectivity end to end

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_7af13b2d

## Body
Goal: prove the migrated MCP servers run on pve.local and that Hermes can actually use them.

Approach:
1. On pve.local: `systemctl start mcp-*`, then check `systemctl status` and the journal for each unit. Health-check HTTP ports; for stdio servers run the start command manually and confirm an MCP initialize handshake responds.
2. From the Hermes host: restart Hermes, list configured MCP servers/tools, and invoke at least one tool per migrated server.
3. For failures diagnose logs, port conflicts, and missing env vars; fix small issues directly and file follow-ups for the rest.

Acceptance: a table of server -> running (yes/no) -> Hermes sees tools (yes/no) -> smoke-test result, with every migrated server healthy or explicitly called out with a follow-up. Do not decommission the originals on the mini yet; note that they can be removed after sign-off.

## Recent work by @default
- t_144508f3 — Update Hermes MCP config to target pve.local (2026-12-18 15:36, just now): Repointed the 4 migrated MCP servers (agentmemory, docmost, zen, ollama-router) at pve's /opt/mcp installs in all 5 Hermes configs (root + default/ctc/free/systems), keeping server names stable; every
- t_3acafcc6 — Rsync portable MCP servers to pve.local and install dependencies (2026-12-18 15:02, 34m ago): Migrated all 4 PORTABLE MCP servers from Mini.local to pve.local and made them runnable under systemd: agentmemory (:3111 MCP/REST, :3113 viewer, :49134 engine), docmost-mcp (:9701), mcp-ollama-router
- t_912d0aa4 — Prepare pve.local: target dirs, runtimes, and service supervision (2026-12-18 14:31, 1h ago): pve.local is ready to host the portable MCP servers. Created /opt/mcp/{agentmemory,docmost-mcp,mcp-ollama-router,zen-mcp-server,logs,shared} (davec:davec, setgid 2775) and verified all runtimes: node 
- t_dd4ebcfb — Inventory and classify MCP servers in mini:~/MCP_Local (2026-12-18 14:20, 1h ago): Inventoried all 7 top-level items under mini:~/MCP_Local (read-only) and classified 3 MAC_ONLY (turboquant-mlx, turboquant-mlx-work, hermes-webui-desktop-companion) vs 4 PORTABLE (agentmemory, docmost
- t_d289b758 — Fix CUA (2026-12-18 13:59, 1h ago): Fixed the real CUA defect: cua-spaces 0.4.0's CuaSpaceEnvironment._wrap_command() rejected the cwd_fallback kwarg Hermes v1.0.6 execute() passes, so every terminal-tool command failed with TypeError.


work kanban task t_7af13b2d

### 🤖 Assistant — 2026-12-18T21:37:38Z

<details><summary>Reasoning</summary>

rt1.prd1.hBOuqBfBNlF1bNQYdd3Y1nSqV9AmOEgSZvj/v1yyp6jkLnCHDWKPg2M2xTMEeIjBYUKXn5R+96KVZ676WSS1ftZJzYMsyeZNT6QKs3wpzhijrXvr0pMZN5OndtqXQw4HkNuhxmRSFsI9kZl07jxFiOIcEFgZZ5h312hJidgyE2lx9qNlO+yAZ8uVdCsEV5PRrpcepn97CguDSRlv9yBd06F8DPlTTRAWwiGVqOKC+mMSAm9BTJpdJPwfNk5lCkkcV2iOLEViIflgFiWdswvGtPV39UpSTab54fc2cuAHm4bDMUKbthbBzyqasXyVKEZYGJ78XclwCeF3BCGAWoh/fI8tPz9bZoVVbFNk7jENqii+jbHjiM/TOaNo6MwRZerIvrD4aa9veUXMAtmhCr2ZHgXnWz29zFpoN7JhMJWo+Okao4EAUIKrMR7GtOexCdgX+bMPjeeLdbAdMz4P61kvHLo1gdBIArJCXub6JX49Esjh26VjfDo9sONrNN1B6HkNbiwrJ5KVoGf2S/E9MQxfSqr8s7VKNpZaucO58luZhFn1ZSpoYtK4aEnkH806juvxtILXDi6kTlaum3ZpYLv7keIWPTGfI3uAxPt2HnMZH6yOOgyegXf4XcNjIUKc6MFPX+9Lz6gVbZb/zv1+dO9Ugn5He/JM8o5T2C4S54wz8SNdIWz3XHgIm9SIBbdrXqMFmwpS1BAo+h9cx6XG3LWUbM+1TYWO1szirpnUqx/ROvpAguo9PKE9699k1mDgA9SrO0c4K9kCBlRLYl0tXv4nrYyptEENBQSe85I0x58ySqLf4wz0UawPKqrjI2rkxTvWgVCClGQQVWT6cuZwlTWS4sVAQrg+pcmY2NLr+1fD9JXVOO4IpVwp6n3kOUT8ZSwF3RS3mZY+DNdZoMH/AEePAEe8VXEMKv
