---
type: CommandRun
title: Verified reminders-kanban plugin presence in Hermes config and logs
description: Searched ~/.hermes/config.yaml and ~/.hermes/logs/gateway.log for reminders-kanban references
resource: agentmemory://observation/obs_mxu4bbrr_d29fcdcaf910
tags: ["Hermes plugin configuration", "YAML config parsing", "gateway log inspection", "commandrun"]
timestamp: 2026-12-19T07:50:59.415506+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to locate reminders-kanban in the Hermes configuration and gateway logs. The plugin is confirmed present in ~/.hermes/config.yaml at line 851, but no related activity appears in ~/.hermes/logs/gateway.log, indicating the plugin is configured but not recently invoked or logged.

## Facts
- reminders-kanban found at line 851 in /home/davec/.hermes/config.yaml, listed between personal-assistant and web-search-plus plugins
- Config context lines 848-853 show obsidian, openrouter-provider, personal-assistant, reminders-kanban, web-search-plus, whiteboard
- grep of /home/davec/.hermes/logs/gateway.log for 'reminders' returned no matching entries
- Command exit code was 0, duration 323ms, no errors

## Concepts
- Hermes plugin configuration
- YAML config parsing
- gateway log inspection

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/logs/gateway.log`

_Importance: 3 · Confidence: 1_
