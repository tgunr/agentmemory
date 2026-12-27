---
type: FileRead
title: Read sync-quick-commands.py script
description: /Users/davec/.hermes/scripts/sync-quick-commands.py (lines 1-80 of 119)
resource: agentmemory://observation/obs_muuqt1lf_eba2b6fa8be3
tags: ["configuration synchronization", "YAML round-trip editing", "slash commands", "profile config management", "fileread"]
timestamp: 2026-10-05T04:21:30.576467+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Read the sync-quick-commands.py Python script which serves as the single source of truth for shared slash commands across Hermes profiles. The script makes the root config.yaml canonical for specific quick commands and propagates them to all profile configs while preserving formatting and leaving other settings intact.

## Facts
- Script syncs shared slash commands (/classify, /route, /optimize, /apply, /apply-show) from root ~/.hermes/config.yaml to every profile's config.yaml
- Uses ruamel.yaml round-trip to preserve comments and formatting in profile configs
- Supports dry-run mode (default) and --apply mode for writing changes
- Only overwrites SHARED_CMDS quick_command keys; all other quick_commands and settings are left untouched
- Loads command names from shared-commands.txt if present, falls back to hardcoded defaults
- Errors out if root config.yaml is missing any shared command keys

## Concepts
- configuration synchronization
- YAML round-trip editing
- slash commands
- profile config management

## Files
- `/Users/davec/.hermes/scripts/sync-quick-commands.py`

_Importance: 4 · Confidence: 1_
