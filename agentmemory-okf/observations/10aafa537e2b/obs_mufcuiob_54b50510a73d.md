---
type: CommandRun
title: Grep found WebUI references across Hermes codebase
description: Searched ~/.hermes/hermes-agent for webui/WebUI/WEBUI in Python files, excluding tests
resource: agentmemory://observation/obs_mufcuiob_54b50510a73d
tags: ["WebUI integration", "OpenAI-compatible API", "session key management", "per-session isolation", "PID lock", "hermes-webui", "commandrun"]
timestamp: 2026-09-24T09:54:12.101883+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the Hermes agent codebase for WebUI-related references in Python files. The results show extensive WebUI integration across terminal tools, gateway, service manager, config, tips, and web server modules, primarily around OpenAI-compatible API endpoints, session key management, and external frontend compatibility (Open WebUI, LibreChat, LobeChat, Karakeep). A worktree copy under .kilo/worktrees/foil-mailman contains parallel references.

## Facts
- Command searched for webui/WebUI/WEBUI pattern in *.py files under ~/.hermes/hermes-agent, excluding test files
- terminal_tool.py lines 107, 394, 442, 457 reference WebUI session keys and per-session isolation
- backup.py line 859 mentions WebUI holding unlinked inodes open for session writing
- gateway.py line 175 notes external apps (Open WebUI, Karakeep) ride a logged-in subscription
- service_manager.py line 460 references WebUI helper grabbing PID lock
- tips.py lines 182, 367, 427 document OpenAI-compatible endpoint for Open WebUI and LibreChat
- config_defaults.py lines 3067, 3079 describe API server enabling WebUI/LobeChat/OpenWebUI connections
- web_server_messaging.py line 188 and web_server_files.py line 101 reference Open WebUI integration
- run_agent.py line 49 mentions TUI/WebUI pickers for resumable chats
- Duplicate references exist in ~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/ worktree

## Concepts
- WebUI integration
- OpenAI-compatible API
- session key management
- per-session isolation
- PID lock
- hermes-webui

## Files
- `~/.hermes/hermes-agent/tools/terminal_tool.py`
- `~/.hermes/hermes-agent/hermes_cli/backup.py`
- `~/.hermes/hermes-agent/hermes_cli/subcommands/gateway.py`
- `~/.hermes/hermes-agent/hermes_cli/service_manager.py`
- `~/.hermes/hermes-agent/hermes_cli/tips.py`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.hermes/hermes-agent/hermes_cli/web_server_messaging.py`
- `~/.hermes/hermes-agent/hermes_cli/web_server_files.py`
- `~/.hermes/hermes-agent/run_agent.py`
- `~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tools/terminal_tool.py`
- `~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/hermes_cli/web_server.py`

_Importance: 5 · Confidence: 1_
