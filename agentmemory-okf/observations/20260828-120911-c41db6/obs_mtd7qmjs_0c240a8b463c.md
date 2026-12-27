---
type: discovery
title: Hermes.app installation reconnaissance on mini.local
description: SSH backend host checks app.asar, patch marker, and connections.json
resource: agentmemory://observation/obs_mtd7qmjs_0c240a8b463c
tags: ["Hermes.app", "app.asar patching", "connections.json", "macOS Application Support", "discovery"]
timestamp: 2026-08-28T17:15:57.733477+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A reconnaissance command ran on ssh backend mini.local to verify the Hermes.app installation state. It confirmed app.asar is present but does not contain the expected patch marker, and that connections.json exists in Application Support with restricted permissions. This establishes the baseline before any patching or configuration changes.

## Facts
- Hostname is mini.local
- /Applications/Hermes.app/Contents/Resources/app.asar exists (8824431 bytes, owned by davec:staff)
- Patch marker "profile-rail-v2-gateway" not found directly in installed app.asar
- No other Hermes.app installs found on mounted volumes under /Volumes
- /Users/davec/Library/Application Support/Hermes/connections.json exists (724 bytes, mode 600)

## Concepts
- Hermes.app
- app.asar patching
- connections.json
- macOS Application Support

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/Library/Application Support/Hermes/connections.json`

_Importance: 5 · Confidence: 1_
