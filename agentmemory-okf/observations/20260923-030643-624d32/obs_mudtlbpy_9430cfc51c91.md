---
type: CommandRun
title: Hermes environment and gateway status check
description: Verified browser-use env key, config browser section, gateway status, and MCP server list
resource: agentmemory://observation/obs_mudtlbpy_9430cfc51c91
tags: ["Hermes gateway", "config.yaml browser section", "browser-use cloud provider", "MCP servers", "launchd supervision", "TELEGRAM_BOT_TOKEN credential sharing", "hermes gateway migrate --multiplex", "commandrun"]
timestamp: 2026-09-23T08:07:24.304999+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command checking the BROWSER_USE_API_KEY presence, browser configuration from config.yaml, gateway status via hermes CLI, and MCP server list. Found the API key is present, browser engine is set to auto with browser-use cloud provider and gateway enabled, the gateway is running under launchd (PID 90183) but has config warnings including a malformed shell_init_files string and multiple profiles sharing TELEGRAM_BOT_TOKEN which parks adapters.

## Facts
- BROWSER_USE_API_KEY count in ~/.hermes/.env is 1
- Browser config: inactivity_timeout 120, command_timeout 30, record_sessions false, allow_private_urls false, engine auto, auto_local_for_private_urls true, cdp_url empty, dialog_policy must_respond, dialog_timeout_s 300, cloud_provider browser-use, use_gateway true
- Camofox config: managed_persistence false, user_id empty, session_key empty, adopt_existing_tab false, rewrite_loopback_urls false, loopback_host_alias host.docker.internal
- Gateway launchd plist at /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist; gateway supervised by launchd PID 90183
- Config issue: terminal.shell_init_files is quoted string instead of YAML list
- Profiles ai, cc, ollama, ranch, shop, systems all share the same TELEGRAM_BOT_TOKEN, causing parked adapters
- MCP servers list was truncated in output

## Concepts
- Hermes gateway
- config.yaml browser section
- browser-use cloud provider
- MCP servers
- launchd supervision
- TELEGRAM_BOT_TOKEN credential sharing
- hermes gateway migrate --multiplex

## Files
- `~/.hermes/.env`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
