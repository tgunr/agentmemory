---
type: CommandRun
title: Explored Hermes configuration directory structure
description: Listed ~/.hermes/ contents and searched for config.yaml
resource: agentmemory://observation/obs_mta029jo_f63c6cc7ce08
tags: ["Hermes configuration directory", "~/.hermes/ config.yaml", "dotfiles directory exploration", "commandrun"]
timestamp: 2026-08-26T11:17:45.297374+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

A terminal command was run to inspect the Hermes application's local configuration directory at ~/.hermes/. The directory listing revealed the primary config.yaml, numerous dated backups, authentication and environment files, and various operational subdirectories. This documents the Hermes config layout for future reference.

## Facts
- Command executed: echo "=== GLOBAL ===" ; ls -la ~/.hermes/ ; ls -la ~/.hermes/profiles/ ; ls -la ~/.hermes/profiles/default/ ; find ~/.hermes -maxdepth 3 -name 'config.yaml'
- Main configuration file exists at ~/.hermes/config.yaml (27935 bytes, modified Aug 26 06:15)
- Multiple config.yaml.bak backups present with timestamps from Jun 13 through Aug 26
- Key files observed: auth.json, .env, .hermes_history, .install_method, channel_directory.json
- Subdirectories include: profiles, bin, cache, cron, desktop, desktop-plugins, desktop-ssh, disk-cleanup, external_skills, gateway, checkpoints, assets, attachments, audio_cache
- Environment is macOS, user is davec (staff group), home directory ~/.hermes/

## Concepts
- Hermes configuration directory
- ~/.hermes/ config.yaml
- dotfiles directory exploration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/auth.json`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
