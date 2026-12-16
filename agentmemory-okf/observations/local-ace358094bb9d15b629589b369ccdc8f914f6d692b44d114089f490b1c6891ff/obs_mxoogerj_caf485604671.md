---
type: CommandRun
title: Verify OpenWarp installation and binary parity
description: Initial read-only diagnostic of OpenWarp.app
resource: agentmemory://observation/obs_mxoogerj_caf485604671
tags: ["binary analysis", "macOS app bundle", "Rust source paths", "parity check", "commandrun"]
timestamp: 2026-12-15T12:28:11.839054+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 4
confidence: 1
---
# Summary

Executed a diagnostic command to verify the installation state of the OpenWarp application. The check confirmed the presence of the binary, its bundle ID, and performed a string analysis to identify embedded build paths and Rust source references.

## Facts
- OpenWarp is installed at /Applications/OpenWarp.app
- Binary path: /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- Bundle identifier: dev.openwarp.OpenWarp
- Binary contains 75 "OpenWarp" strings and 0 "WarpOss" strings
- Embedded build path found: /Volumes/AI/openwarp/target
- Found 34 unique Rust source file paths in strings

## Concepts
- binary analysis
- macOS app bundle
- Rust source paths
- parity check

## Files
- `/Applications/OpenWarp.app`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 4 · Confidence: 1_
