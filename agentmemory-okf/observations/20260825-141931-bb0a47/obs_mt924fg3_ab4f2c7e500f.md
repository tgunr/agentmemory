---
type: FileRead
title: Partial read of Hermes Ollama profile config.yaml
description: Lines 660-689 of 1016-line configuration file
resource: agentmemory://observation/obs_mt924fg3_ab4f2c7e500f
tags: ["YAML configuration", "Hermes profile", "Ollama", "session management", "LSP settings", "fileread"]
timestamp: 2026-08-25T19:27:39.313118+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

A partial read of the Hermes Ollama profile configuration YAML captured lines 660-689, revealing streaming, sessions, onboarding, updates, and LSP settings. The file is 1016 lines total and the read was truncated, indicating more configuration remains beyond line 689. No changes were made; this was an inspection of existing profile settings.

## Facts
- Read offset=660, limit=30 from /Users/davec/.hermes/profiles/ollama/config.yaml
- Visible sections: streaming (enabled: false, transport: auto, edit_interval: 0.8, buffer_threshold: 24, cursor: ' ▉'), sessions (auto_prune: false, retention_days: 90, vacuum_after_prune: true, min_interval_hours: 24, write_json_snapshots: false), onboarding, updates, lsp (enabled: true)
- File has 1016 total lines and 25818 bytes; read was truncated with hint to use offset=690 to continue

## Concepts
- YAML configuration
- Hermes profile
- Ollama
- session management
- LSP settings

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
