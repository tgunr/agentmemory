---
type: CommandRun
title: Inspect Hermes.app PID 71551 args and userData file handles
description: Diagnostic check for which userData dir and connection files the desktop app process has open
resource: agentmemory://observation/obs_mtd86efw_b758cfd70a2c
tags: ["Electron userData directory", "lsof process file inspection", "macOS application process debugging", "connections.json state file", "commandrun"]
timestamp: 2026-08-28T17:28:13.720816+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Investigated the running Hermes desktop Electron process (PID 71551) to determine its userData directory and whether it holds connections.json open. The process has no command-line arguments and only GPU/dawn cache files under ~/Library/Application Support/Hermes open, with no connections.json handle found.

## Facts
- PID 71551 runs the desktop Hermes app binary: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Process launched with no CLI args (empty /proc/cmdline equivalent; ps shows only the binary path)
- lsof shows open files under /Users/davec/Library/Application Support/Hermes/ only for GPU caches: GPUCache/data_0-3, DawnWebGPUCache/data_0-3, DawnGraphiteCache/data_0-1
- No connections.json file is open by PID 71551 (grep for "connections" returned nothing)
- Command exit code 0

## Concepts
- Electron userData directory
- lsof process file inspection
- macOS application process debugging
- connections.json state file

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/Library/Application Support/Hermes/GPUCache/data_0`
- `/Users/davec/Library/Application Support/Hermes/DawnWebGPUCache/data_0`
- `/Users/davec/Library/Application Support/Hermes/DawnGraphiteCache/data_0`

_Importance: 4 · Confidence: 1_
