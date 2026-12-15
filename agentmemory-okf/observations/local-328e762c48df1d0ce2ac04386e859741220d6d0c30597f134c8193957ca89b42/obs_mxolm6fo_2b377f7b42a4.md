---
type: CommandRun
title: Investigate Atuin configuration and daemonization
description: Inspecting config.toml and startup routines for Atuin
resource: agentmemory://observation/obs_mxolm6fo_2b377f7b42a4
tags: ["atuin configuration", "shell daemon", "config.toml", "daemon-fuzzy search", "commandrun"]
timestamp: 2026-12-15T11:08:42.132744+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 4
confidence: 1
---
# Summary

The user executed a series of grep and system commands to audit the Atuin shell history configuration. The results reveal the active sync server, daemon settings, and confirmed that the daemon is configured to autostart.

## Facts
- Atuin sync_address is set to http://pve.local:8888
- Atuin daemon is enabled (enabled = true, autostart = true)
- search_mode is set to daemon-fuzzy
- enter_accept is true
- System uptime is 20 minutes

## Concepts
- atuin configuration
- shell daemon
- config.toml
- daemon-fuzzy search

## Files
- `~/.config/atuin/config.toml`

_Importance: 4 · Confidence: 1_
