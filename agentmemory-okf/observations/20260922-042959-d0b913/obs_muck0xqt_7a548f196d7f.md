---
type: CommandRun
title: Patch OpenWarp settings.toml for Kilo model fix
description: Terminal command to quit OpenWarp, back up config, and sed-patch Kilo entry and default model
resource: agentmemory://observation/obs_muck0xqt_7a548f196d7f
tags: ["OpenWarp settings TOML config", "sed -i BSD macOS in-place edit", "UUID generation via uuidgen", "model configuration byop::kilo-auto", "commandrun"]
timestamp: 2026-09-22T10:51:50.352039+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

A terminal command tried to quit OpenWarp, back up settings.toml, and patch the Kilo model config plus default model selection. The model change applied but the two Kilo-specific edits (empty id and trailing-space name) failed to match their sed patterns, leaving the Kilo entry unrepaired and requiring further fixes.

## Facts
- osascript quit of OpenWarp failed with "User canceled" (-128); app was not terminated
- Backups created: /tmp/settings.toml.bak-kilo-fix and /Users/davec/.openwarp/settings.toml.pre-kilo-fix
- New UUID generated: 42e763a7-3c77-4992-88ae-7b59b351ed73
- last_used_model_id successfully changed from byop::kilo-auto/balanced to byop::kilo-auto/free (line 5214)
- sed replacement for id = "" (line 72) did not take effect; line still shows id = ""
- sed replacement for name = "Kilo    " (line 4618) did not take effect; line still shows name = "Kilo    " with trailing spaces
- Exit code 0; grep output shows other entries (7d81511e-0ab9-4bfc-aad2-e2d9154e9581 at 4623, OLLAMA at 4715/4720, Ollama Cloud at 5202)

## Concepts
- OpenWarp settings TOML config
- sed -i BSD macOS in-place edit
- UUID generation via uuidgen
- model configuration byop::kilo-auto

## Files
- `/Users/davec/.openwarp/settings.toml`
- `/tmp/settings.toml.bak-kilo-fix`

_Importance: 6 · Confidence: 1_
