---
type: CommandRun
title: List Hermes config files via SSH on pro.local
description: SSH command executed to inspect Hermes application support directories and JSON preference files
resource: agentmemory://observation/obs_mvuhb946_69e0eb90dfda
tags: ["SSH remote command execution", "Hermes application configuration", "JSON preference files", "macOS Application Support directory", "commandrun"]
timestamp: 2026-10-30T04:35:26.307280+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

A terminal command was run over SSH to pro.local to list the contents of the Hermes application support directory and locate JSON configuration files. The output revealed both application cache/runtime directories and multiple JSON state files spread across ~/.hermes and ~/Library/Application Support/Hermes, providing insight into Hermes' configuration layout on this macOS system.

## Facts
- SSH connection made to pro.local as part of a post_tool_call hook
- Hermes Application Support directory contains: Cache, Code Cache, Cookies, GPUCache, Local Storage, Preferences, Session Storage, SharedStorage, and other subdirectories
- JSON preference files found under /Users/davec/.hermes including auth.json, gateway_state.json, connections.json, desktop-installed-apps.json, provider_models_cache.json, and others
- JSON preference files found under /Users/davec/Library/Application Support/Hermes including zoom-state.json, connections.json, project-dir.json, connection.json, desktop-installation.json, and others
- Command exit code was 0 with no errors

## Concepts
- SSH remote command execution
- Hermes application configuration
- JSON preference files
- macOS Application Support directory

## Files
- `/Users/davec/.hermes/auth.json`
- `/Users/davec/.hermes/gateway_state.json`
- `/Users/davec/.hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/desktop-installation.json`

_Importance: 4 · Confidence: 1_
