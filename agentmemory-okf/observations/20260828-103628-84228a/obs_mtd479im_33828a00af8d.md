---
type: CommandRun
title: Explored ~/.hermes directory structure
description: Inspected Hermes config, env, backups, and app support dirs
resource: agentmemory://observation/obs_mtd479im_33828a00af8d
tags: ["Hermes configuration", "launchd gateway", "config backups", "commandrun"]
timestamp: 2026-08-28T15:36:55.530111+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Explored the top-level ~/.hermes tree to locate configuration, environment, and desktop integration files. Found an active config.yaml alongside many timestamped backups and several corrupt variants, indicating frequent config edits. Output was truncated before full desktop app support and launchd results.

## Facts
- ~/.hermes directory exists with ~2GB total size and 132 entries
- config.yaml present (26,018 bytes), plus numerous dated backups and corrupt variants
- .env file present (25,544 bytes); auth.json present (14,203 bytes)
- Subdirectories include bot_relay, cache, cron, desktop, credentials, checkpoints, attachments, assets, audio_cache, bin, bootstrap-cache
- .git repository present; .hermes_history (85,301 bytes) and .skills_prompt_snapshot.json present
- launchctl hermes grep returned no visible matches (truncated output)

## Concepts
- Hermes configuration
- launchd gateway
- config backups

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/auth.json`

_Importance: 3 · Confidence: 1_
