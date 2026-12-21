---
type: CommandRun
title: Inspected Hermes application configuration files
description: Terminal command listed and cat'd JSON config files under ~/Library/Application Support/Hermes
resource: agentmemory://observation/obs_mxw015be_3f47c539a72b
tags: ["Hermes application configuration", "SSH connection profiles", "JSON config files", "commandrun"]
timestamp: 2026-12-20T15:26:38.378774+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A terminal command enumerated and displayed Hermes application configuration JSON files to inspect the active profile, project directory, and SSH connection definitions. This reveals the local development environment setup, including a primary local connection and two configured SSH hosts (pve and pro). A plaintext token in connections.json was identified and removed from the record to avoid leaking credentials.

## Facts
- Hostname is Mini.local; user is davec
- Hermes config directory: /Users/davec/Library/Application Support/Hermes/
- active-profile.json: profile "default"; connectionProfiles local→develop, hermes-polymicro-net→default; imported true
- project-dir.json: dir "/Users/davec/Documents/Hermes"
- connections.json version 2; primary connection "local"; connections include local (this device), pve (ssh 10.1.2.1 user davec), pro (ssh 192.168.88.128)
- connections.json contained a plaintext SSH token value which was stripped from this record
- Other Hermes JSON files present: backend-ownership, connection, desktop-installation, disable-f12, keep-awake, minimize-to-tray, native-theme, prepared-submissions, preview-signins, quick-entry, secure-token-storage, translucency, user-device, window-state, zoom-state

## Concepts
- Hermes application configuration
- SSH connection profiles
- JSON config files

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Users/davec/Library/Application Support/Hermes/active-profile.json`
- `/Users/davec/Library/Application Support/Hermes/project-dir.json`
- `/Users/davec/Library/Application Support/Hermes/connection.json`

_Importance: 5 · Confidence: 1_
