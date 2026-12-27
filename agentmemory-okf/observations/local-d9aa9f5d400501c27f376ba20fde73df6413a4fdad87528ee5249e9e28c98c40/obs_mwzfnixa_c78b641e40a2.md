---
type: Error
title: macOS TCC microphone permission check failed
description: Attempted to query TCC.db and tccutil for kTCCServiceMicrophone
resource: agentmemory://observation/obs_mwzfnixa_c78b641e40a2
tags: ["macOS TCC permissions", "microphone authorization", "SIP protected database", "error"]
timestamp: 2026-11-27T20:27:32.878146+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

A command tried to inspect macOS microphone permission state via the TCC database and tccutil. The TCC.db is inaccessible due to macOS protections, and tccutil was invoked with an invalid "list" subcommand. An alternative approach (e.g., checking via system preferences or a Swift/Obj-C API) is needed.

## Facts
- sqlite3 could not open /Users/davec/Library/Application Support/com.apple.TCC/TCC.db (permission/SIP protected)
- tccutil invocation was incorrect: command requires "reset SERVICE [BUNDLE_ID]" syntax; "list" is not a valid subcommand
- Neither method successfully retrieved microphone authorization status

## Concepts
- macOS TCC permissions
- microphone authorization
- SIP protected database

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
