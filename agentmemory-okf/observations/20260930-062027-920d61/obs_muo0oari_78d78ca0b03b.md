---
type: CommandRun
title: Inspect Hermes Application Support and cache directories
description: Checked for logs, crash reports, and cache contents on macOS
resource: agentmemory://observation/obs_muo0oari_78d78ca0b03b
tags: ["Hermes desktop app", "macOS Application Support", "cache inspection", "commandrun"]
timestamp: 2026-09-30T11:23:22.108195+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

Explored Hermes-related directories on macOS to locate logs and crash reports. Application Support has standard Electron-like state files, while ~/.hermes/cache holds model and tool discovery caches. No crash reports were present.

## Facts
- ~/Library/Application Support/Hermes/ exists with Preferences, TransportSecurity, connections.json, backend-ownership.json, window-state.json, and Session Storage
- No Hermes crash reports found in ~/Library/Logs/DiagnosticReports/
- ~/.hermes/cache/ contains endpoint_model_metadata.json, mcp_schema_cache.json, model_catalog.json, tool_discovery_cache.json, and other cached files
- SingletonLock points to Mini.local-86765; SingletonSocket in scoped_dirOginn4 temp dir

## Concepts
- Hermes desktop app
- macOS Application Support
- cache inspection

## Files
- `~/Library/Application Support/Hermes/`
- `~/.hermes/cache/`

_Importance: 2 · Confidence: 1_
