---
type: CommandRun
title: Listed ~/.hermes directory contents
description: Inspected the Hermes agent installation layout and configuration files
resource: agentmemory://observation/obs_muflxdkv_687fee083c36
tags: ["Hermes agent directory structure", "terminal directory listing", "commandrun"]
timestamp: 2026-09-24T14:08:22.010074+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

The command explored the Hermes agent home directory to understand its layout and locate relevant configuration or application folders. The listing revealed a large, active installation with many runtime and config directories, but the output was cut off before the specific subdirectory checks completed.

## Facts
- The command changed into ~/.hermes and ran ls -la, then attempted to list the hermes-agent and apps/desktop subdirectories.
- ~/.hermes is owned by user davec and contains config.yaml (30629 bytes), .env, auth.json, .hermes_history (99634 bytes), cron/, cache/, bot_relay/, desktop/, backups/, and checkpoints/.
- The output was truncated before the hermes-agent or apps/desktop subdirectory listings appeared.

## Concepts
- Hermes agent directory structure
- terminal directory listing

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/auth.json`

_Importance: 2 · Confidence: 1_
