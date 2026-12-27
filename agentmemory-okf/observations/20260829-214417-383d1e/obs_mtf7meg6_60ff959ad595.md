---
type: file_write
title: Created sync-quick-commands.py to propagate shared slash commands to Hermes profiles
description: Wrote 3270 bytes to /Users/davec/.hermes/scripts/sync-quick-commands.py
resource: agentmemory://observation/obs_mtf7meg6_60ff959ad595
tags: ["YAML round-trip preservation", "Hermes profile config sync", "slash command synchronization", "file_write"]
timestamp: 2026-08-30T02:48:12.960412+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A Python script was written to ~/.hermes/scripts/sync-quick-commands.py that acts as a single source of truth for shared slash commands. It reads the root Hermes config as canonical for classify, route, and optimize quick commands, then pushes those exact keys into every profile's config.yaml while preserving all other settings and formatting via ruamel.yaml round-trip YAML. The file was written successfully (3270 bytes) with directories created as needed and passed lint verification.

## Facts
- Script synchronizes classify, route, and optimize quick_command keys from root ~/.hermes/config.yaml to all profile config.yaml files
- Uses ruamel.yaml round-trip parsing to preserve comments and formatting in profile configs
- Supports dry-run mode (default) and --apply mode to write changes
- Only overwrites the three shared quick_command keys; all other quick_commands and settings are left untouched
- Write verified with lint status ok, bytes_written 3270, dirs_created true

## Concepts
- YAML round-trip preservation
- Hermes profile config sync
- slash command synchronization

## Files
- `/Users/davec/.hermes/scripts/sync-quick-commands.py`

_Importance: 5 · Confidence: 1_
