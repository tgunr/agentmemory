---
type: FileRead
title: Read _spawn_hermes_action in web_server_gateway.py
description: post_tool_call hook output from reading hermes CLI gateway module
resource: agentmemory://observation/obs_mxyf8npk_aebde85f988c
tags: ["subprocess spawning", "action logging", "sudo elevation", "hermes CLI", "fileread"]
timestamp: 2026-12-22T08:07:55.400524+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook returned the contents of web_server_gateway.py, revealing the _spawn_hermes_action function that manages detached subprocess execution for hermes CLI actions. It handles logging, action ID durability via sidecar files, and sudo elevation for system-scope gateway operations, falling back to a RuntimeError when passwordless sudo is unavailable for root-required actions.

## Facts
- Function _spawn_hermes_action defined at line 527 of web_server_gateway.py
- Spawns hermes subcommands detached via subprocess.Popen through runtime_command launcher
- Writes action start markers to shared action log with timestamp and optional HERMES_ACTION_ID
- Persists action ID to sidecar file {_ACTION_LOG_DIR}/{name}.action_id for dashboard restarts
- Elevates to sudo -n for system-scope gateway actions; raises RuntimeError if passwordless sudo unavailable
- Uses _sudo_noninteractive_ok from update_cmd_fleet to verify NOPASSWD sudo access
- Supports optional output file parameter to bypass shared action log and action-status route

## Concepts
- subprocess spawning
- action logging
- sudo elevation
- hermes CLI

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server_gateway.py`

_Importance: 4 · Confidence: 1_
