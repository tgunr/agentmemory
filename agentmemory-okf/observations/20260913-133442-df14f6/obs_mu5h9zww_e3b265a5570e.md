---
type: CommandRun
title: List ~/.hermes directory contents
description: Exploring Hermes agent configuration and state files
resource: agentmemory://observation/obs_mu5h9zww_e3b265a5570e
tags: ["Hermes AI agent", "configuration management", "directory structure exploration", "commandrun"]
timestamp: 2026-09-17T12:00:30.982667+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of ~/.hermes to discover the Hermes AI agent's directory structure. The output reveals configuration files (config.yaml, auth.json, .env), state files, a large debug log, and multiple subdirectories for caching, backups, desktop integration, and cron jobs. This establishes the key file locations and project layout for the Hermes agent.

## Facts
- ~/.hermes is the Hermes AI agent home directory owned by user davec on macOS
- Key files found: config.yaml (28770 bytes, modified Sep 17 06:17), auth.json (5701 bytes), .env (25611 bytes)
- Multiple config.yaml backups exist (.bak, .bak-20260827, .bak.optimize variants)
- agentmemory_observer_debug.log is 19.5 MB and was modified Sep 17 07:00
- Subdirectories include: cache, backups, cron, desktop, desktop-plugins, desktop-ssh, gateway, bin, attachments, assets, checkpoints, disk-cleanup, external_skills
- State/lock files present: .hermes-update-in-progress.mutex, .restart_pending.json, .last-hermes-start

## Concepts
- Hermes AI agent
- configuration management
- directory structure exploration

## Files
- `~/.hermes`
- `~/.hermes/config.yaml`
- `~/.hermes/auth.json`
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
