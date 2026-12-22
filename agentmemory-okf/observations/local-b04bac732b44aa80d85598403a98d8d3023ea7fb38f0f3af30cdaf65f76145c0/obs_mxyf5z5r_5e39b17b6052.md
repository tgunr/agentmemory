---
type: FileRead
title: Read systemd service management code in gateway.py
description: File read at offset 3440 showing scope resolution, HERMES_HOME validation, and uninstall logic
resource: agentmemory://observation/obs_mxyf5z5r_5e39b17b6052
tags: ["systemd service management", "HERMES_HOME validation", "Python CLI", "unit file uninstall", "fileread"]
timestamp: 2026-12-22T08:05:50.271274+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

The agent read a section of gateway.py containing systemd service lifecycle management functions. The code handles system/user scope selection, validates HERMES_HOME ownership before removing units to avoid taking down another install's gateway, and performs uninstall by stopping/disabling/unlinking unit files followed by daemon-reload. This is part of the Hermes CLI gateway service management.

## Facts
- Read file /home/davec/.hermes/hermes-agent/hermes_cli/gateway.py with limit 200, offset 3440
- Function _systemd_scope_preamble resolves systemd scope, enforces root for system services or user D-Bus preflight, and optionally requires the unit to be installed
- Function _systemd_unit_belongs_to_current_home refuses removal when the installed unit pins a different HERMES_HOME than the current process
- Function systemd_uninstall stops, disables, unlinks the systemd unit file, and runs daemon-reload
- Function _print_service_not_installed begins around line 3503

## Concepts
- systemd service management
- HERMES_HOME validation
- Python CLI
- unit file uninstall

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway.py`

_Importance: 5 · Confidence: 1_
