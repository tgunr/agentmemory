---
type: CommandRun
title: Search for configuration files
description: Searching OpenWarp application support directory
resource: agentmemory://observation/obs_muci6b0p_c655dfd7a8c6
tags: ["configuration discovery", "file system search", "TOML configuration", "commandrun"]
timestamp: 2026-09-22T10:00:01.604887+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 0.9
---
# Summary

The system attempted to locate configuration or settings files (TOML, settings*, config*) within the OpenWarp application support directory. The command returned no results, indicating configuration may be stored elsewhere or uses different naming conventions.

## Facts
- Command executed: find "/Users/davec/Library/Application Support/dev.openwarp.OpenWarp" -maxdepth 3 \( -name '*.toml' -o -name 'settings*' -o -name 'config*' \)
- No files were found matching the criteria within the specified depth

## Concepts
- configuration discovery
- file system search
- TOML configuration

## Files
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp`

_Importance: 2 · Confidence: 0.9_
