---
type: CommandRun
title: Checked reminders-kanban plugin in Hermes config
description: Ran grep on ~/.hermes/config.yaml to verify plugin status
resource: agentmemory://observation/obs_mxu4c4l6_97fcdaf9b82a
tags: ["Hermes config", "plugin configuration", "reminders-kanban", "YAML config", "commandrun"]
timestamp: 2026-12-19T07:51:36.762642+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected ~/.hermes/config.yaml to determine whether the reminders-kanban plugin is installed and enabled in Hermes. The grep output confirms the plugins section exists at line 779 and reminders-kanban appears under enabled at line 851, indicating the plugin is configured as active.

## Facts
- Command searched ~/.hermes/config.yaml for plugin, enabled, disabled, and reminders-kanban entries
- Line 779: plugins:, line 780: disabled:, line 834: enabled:, line 851: - reminders-kanban
- Command exited with code 0, status ok, no error

## Concepts
- Hermes config
- plugin configuration
- reminders-kanban
- YAML config

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
